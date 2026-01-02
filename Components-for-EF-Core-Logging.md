The default log view experience offered here in [SerilogGrid.razor](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.RCL/SerilogGrid.razor) is general purpose. When you need to inspect/debug EF Core query activity, some limitations of this view become apparent. See [issue 52](https://github.com/adamfoneil/SerilogBlazor/issues/52). To address this, I added a couple new components for viewing SQL, parameters, affected objects, and call locations.

A new search bar: [EFSearchBar.razor](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.RCL/EFCore/EFSearchBar.razor)

<details>
  <summary>Screenshot</summary>
<img alt="image" src="https://github.com/user-attachments/assets/df91acc6-ed09-48ee-a5c6-0b34aac3a0d0" />
</details>

A new grid: [SerilogEFGrid.razor](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.RCL/EFCore/SerilogEFGrid.razor)

<details>
  <summary>Screenshot</summary>
<img alt="image" src="https://github.com/user-attachments/assets/87686a02-1a29-4aa2-b3c5-b6c1a9023b18" />
</details>

The raw Serilog data doesn't surface this info (object names, query intent, call locations via `Tags`) in an obvious way. It's there, but I wanted to extract/transform it for more straightforward, efficient querying. To that end, I added an abstract class [EFQueryIndexer.cs](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.Abstractions/EFCore/EFQueryIndexer.cs) and related DTO type `SerilogEFEntry`. It's abstract because Serilog data varies by database platform. I wanted to define some common indexing behavior, but allow platform-specific particulars. It's also setup to be [Coravel invocable](https://docs.coravel.net/Invocables/) as a background job -- in case you want to run this indexing job periodically automatically. It turned out I haven't needed this capability so far. (I refresh the index explicitly when viewing the log page.)

The other low-level piece of this is [ISerilogEFQuery.cs](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.Abstractions/EFCore/ISerilogEFQuery.cs). Different Serilog implementations will execute queries in different ways, so I specify an interface only for this. I'll show my implementation below. Your implementation gets [injected in the SearchBar component](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.RCL/EFCore/EFSearchBar.razor#L2). When you execute a search, the underlying query is run, and the results are "broadcast" [via event](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.RCL/EFCore/EFSearchBar.razor#L125) to any listening components. This is how the grid view gets updated.

## Implementation

I don't have an open source repo where I put all this in use, but I can share the code here. The actual web UI is very simple -- bringing both the search bar and results grid together. The `EFSearchBar` and `SerilogEFGrid` come from the [Serilog.Blazor.RCL](https://www.nuget.org/packages/Serilog.Blazor.RCL) Nuget package.

<details>
  <summary>Viewer Page</summary>

```csharp
@page "/Admin/Serilog/EFCore"
@using SerilogBlazor.Abstractions.EFCore
@using SerilogBlazor.RCL.EFCore
@using Services.EFLogging
@inject PostgresQueryIndexer Indexer
@inject ISerilogEFQuery Query

<EFSearchBar SearchExecuted="OnSearchExecuted" />

<SerilogEFGrid Entries="entries" />

@code {
    private IEnumerable<SerilogEFEntry> entries = [];

    protected override async Task OnInitializedAsync()
    {
        await Indexer.Invoke();
        entries = await Query.ExecuteAsync();
    }

    private void OnSearchExecuted(IEnumerable<SerilogEFEntry> results)
    {
        entries = results;
    }
}
```

</details>

What about these two injected services?

```csharp
@inject PostgresQueryIndexer Indexer
@inject ISerilogEFQuery Query
```

These are the parts you have to implement in your app. I could roll parts of this into the database-specific projects in this repo. That would make it easier for anyone adopting this. But it's pretty hard to debug new NuGet packages, so I offloaded all the app-specific code to my target application where I could iterate much faster. (And this needed a lot of iteration! I got a lot of Copilot help with many of the particulars here. I make it look sort of easy here, but quite a lot was broken even with Copilot help -- but yes Copilot made it _much_ faster to develop this.)

But here's the query indexer:

<details>
  <summary>PostgresQueryIndexer.cs</summary>

```csharp
using Dapper;
using Database;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;
using SerilogBlazor.Abstractions;
using SerilogBlazor.Abstractions.EFCore;
using System.Text.Json;

namespace Services.EFLogging;

public class PostgresQueryIndexer(
	IDbContextFactory<ApplicationDbContext> dbFactory,
	IOptions<PostgresQueryIndexer.Options> options,
	ILogger<PostgresQueryIndexer> logger) : EFQueryIndexer(logger)
{
	public class Options
	{
		public string TimeZone { get; set; } = "UTC";
		public string SchemaName { get; set; } = "public";
		public string TableName { get; set; } = "serilog";
	}

	private readonly IDbContextFactory<ApplicationDbContext> _dbFactory = dbFactory;
	private readonly Options _options = options.Value;
	private readonly ILogger<PostgresQueryIndexer> _logger = logger;

	private readonly HashSet<string> _objectNames = new(StringComparer.OrdinalIgnoreCase);
	private bool _objectNamesLoaded = false;

	// Compiled regex patterns for performance
	private static readonly System.Text.RegularExpressions.Regex ParameterRegex =
		new(@"@\w+='[^']*'|@\w+=\d+|@\w", System.Text.RegularExpressions.RegexOptions.Compiled);

	private static readonly System.Text.RegularExpressions.Regex TagRegex =
		new(@"^\s*--\s*(.+?)(?:\r?\n|$)", System.Text.RegularExpressions.RegexOptions.Compiled | System.Text.RegularExpressions.RegexOptions.Multiline);

	private static async Task<RowLogMarker> GetRowMarker(ApplicationDbContext db)
	{
		const string MarkerName = "SerilogEFIndexer";
		return await db.RowLogMarkers.SingleOrDefaultAsync(m => m.Name == MarkerName) ?? new() { Name = MarkerName };
	}

	protected override SerilogEFEntry? ParseEFCoreQuery(SerilogEntry logEntry)
	{
		try
		{
			Dictionary<string, object> inlineProperties = (logEntry.Properties.TryGetValue("Properties", out var content)) ? ParseJsonProperties(content.ToString()) : [];

			// Extract SQL from the commandText property
			string? sql = null;
			if (inlineProperties.TryGetValue("commandText", out var commandText))
			{
				sql = commandText?.ToString();
			}

			// if there's no SQL, something has gone wrong
			if (string.IsNullOrEmpty(sql)) return null;

			// Determine action (SELECT, INSERT, UPDATE, DELETE)
			var action = DetermineAction(sql);

			// Extract object names from the SQL
			var objectNames = ExtractObjectNames(sql);

			// Extract parameters if available
			var parameters = ExtractParameters(inlineProperties);

			// Extract elapsed time from properties
			long elapsedMs = 0;
			if (inlineProperties.TryGetValue("elapsed", out var elapsed))
			{
				elapsedMs = elapsed != null && long.TryParse(elapsed.ToString(), out var ms) ? ms : 0;
			}

			// Extract tags from SQL comments
			var tags = ExtractTags(sql);

			return new SerilogEFEntry
			{
				SourceLogId = logEntry.Id,
				AgeText = logEntry.AgeText,
				Timestamp = logEntry.Timestamp.ToUniversalTime(),
				Action = action,
				ObjectNames = objectNames,
				SQL = sql,
				Parameters = parameters,
				Tags = tags,
				ElapsedMS = elapsedMs
			};
		}
		catch (Exception ex)
		{
			_logger.LogWarning(ex, "Failed to parse EF Core query from log entry {LogEntryId}", logEntry.Id);
			return null;
		}
	}

	private static string DetermineAction(string sql)
	{
		var upperSql = sql.TrimStart().ToUpperInvariant();
		if (upperSql.Contains("SELECT ")) return "SELECT";
		if (upperSql.Contains("INSERT ")) return "INSERT";
		if (upperSql.Contains("UPDATE ")) return "UPDATE";
		if (upperSql.Contains("DELETE ")) return "DELETE";
		return "OTHER";
	}

	private string[] ExtractObjectNames(string sql)
	{
		var found = new List<string>();
		var sqlUpper = sql.ToUpperInvariant();

		// Look for object names in the SQL that match our loaded object names
		// Using simple string contains for better performance with case-insensitive comparison
		foreach (var objectName in _objectNames)
		{
			var objectNameUpper = objectName.ToUpperInvariant();
			// Check if the object name appears in the SQL as a separate word
			// Look for it surrounded by quotes, spaces, or common SQL delimiters
			if (sqlUpper.Contains($"\"{objectNameUpper}\"") ||
				sqlUpper.Contains($" {objectNameUpper} ") ||
				sqlUpper.Contains($" {objectNameUpper},") ||
				sqlUpper.Contains($"({objectNameUpper}") ||
				sqlUpper.Contains($" {objectNameUpper})") ||
				sqlUpper.StartsWith($"{objectNameUpper} ") ||
				sqlUpper.EndsWith($" {objectNameUpper}"))
			{
				found.Add(objectName);
			}
		}

		return [.. found.Distinct()];
	}

	private static string[] ExtractParameters(Dictionary<string, object> properties)
	{
		if (properties.TryGetValue("parameters", out var content))
		{
			var paramString = content?.ToString();
			if (string.IsNullOrEmpty(paramString)) return [];
			return paramString.Split([',']);
		}

		return [];
	}

	private static string[] ExtractTags(string sql)
	{
		var tags = new List<string>();

		// Look for SQL comments at the start of lines (format: -- Tag text)
		// These are added by EF Core's TagWith() method
		var matches = TagRegex.Matches(sql);

		foreach (System.Text.RegularExpressions.Match match in matches)
		{
			if (match.Groups.Count > 1)
			{
				var tag = match.Groups[1].Value.Trim();
				if (!string.IsNullOrEmpty(tag))
				{
					tags.Add(tag);
				}
			}
		}

		return [.. tags];
	}

	private class SerilogPostgresEntry
	{
		public int Id { get; init; }
		public DateTime Timestamp { get; init; }
		public int AgeMinutes { get; init; } // calculated as EXTRACT(EPOCH FROM (now() - timestamp))/60
		public string? SourceContext { get; init; }
		public string? RequestId { get; init; }
		public string Level { get; init; } = default!;
		public string MessageTemplate { get; init; } = default!;
		public string Message { get; init; } = default!;
		public string? UserName { get; init; }
		public string? Exception { get; init; }
		public string? PropertyJson { get; init; } // Postgres stores properties as JSON
		public Dictionary<string, object> Properties { get; set; } = [];
	}

	protected override async Task<SerilogEntry[]> QueryLatestLogsAsync()
	{
		using var db = _dbFactory.CreateDbContext();

		var marker = await GetRowMarker(db);

		await LoadObjectNamesAsync(db, _objectNames);

		var query =
			@$"SELECT 
				""id"" AS ""Id"", ""timestamp"" AS ""Timestamp"", 
				EXTRACT(EPOCH FROM (NOW() AT TIME ZONE '{_options.TimeZone}' - ""timestamp""))/60 AS ""AgeMinutes"", 
				""source_context"" AS ""SourceContext"", ""request_id"" AS ""RequestId"", ""level"" AS ""Level"", ""message_template"" AS ""MessageTemplate"", 
				""message"" AS ""Message"", ""exception"" AS ""Exception"", ""properties"" AS ""PropertyJson"", ""user_name"" AS ""UserName""
			FROM ""{_options.SchemaName}"".""{_options.TableName}""
			WHERE ""id"" > @marker AND ""source_context""='Microsoft.EntityFrameworkCore.Database.Command'";

		var cn = db.Database.GetDbConnection();

		var entries = await cn.QueryAsync<SerilogPostgresEntry>(query, new { marker = marker.RowLogId });

		return [.. entries.Select(ToSerilogEntry)];
	}

	private static SerilogEntry ToSerilogEntry(SerilogPostgresEntry source) => new()
	{
		Id = source.Id,
		Timestamp = source.Timestamp,
		AgeText = DateHelper.ParseAgeText(source.AgeMinutes),
		SourceContext = source.SourceContext,
		RequestId = source.RequestId,
		Level = source.Level,
		MessageTemplate = source.MessageTemplate,
		Message = source.Message,
		Exception = source.Exception,
		UserName = source.UserName,
		Properties = ParseJsonProperties(source.PropertyJson)
	};

	private static Dictionary<string, object> ParseJsonProperties(string? propertyJson)
	{
		if (string.IsNullOrEmpty(propertyJson))
			return [];

		try
		{
			var jsonDoc = JsonDocument.Parse(propertyJson);
			var result = new Dictionary<string, object>();

			foreach (var property in jsonDoc.RootElement.EnumerateObject())
			{
				result[property.Name] = property.Value.ValueKind switch
				{
					JsonValueKind.String => property.Value.GetString() ?? string.Empty,
					JsonValueKind.Number => property.Value.GetDecimal(),
					JsonValueKind.True => true,
					JsonValueKind.False => false,
					JsonValueKind.Null => "null",
					_ => property.Value.ToString()
				};
			}

			return result;
		}
		catch (JsonException)
		{
			// If JSON parsing fails, return empty dictionary
			return [];
		}
	}

	private async Task LoadObjectNamesAsync(ApplicationDbContext db, HashSet<string> objectNames)
	{
		// this should add object names (tables, views, functions) to the specified hash set.
		// this is used during ParseEFCoreQuery to discover object names found in queries.
		if (_objectNamesLoaded) return; // Skip if already loaded in this instance

		var cn = db.Database.GetDbConnection();

		// Get table names
		var tables = await cn.QueryAsync<string>(
			@"SELECT table_name 
			FROM information_schema.tables 
			WHERE table_schema = @schema",
			new { schema = _options.SchemaName });

		// Get view names
		var views = await cn.QueryAsync<string>(
			@"SELECT table_name 
			FROM information_schema.views 
			WHERE table_schema = @schema",
			new { schema = _options.SchemaName });

		// Get function names
		var functions = await cn.QueryAsync<string>(
			@"SELECT routine_name 
			FROM information_schema.routines 
			WHERE routine_schema = @schema",
			new { schema = _options.SchemaName });

		foreach (var name in tables.Concat(views).Concat(functions))
		{
			objectNames.Add(name);
		}

		_objectNamesLoaded = true;
	}

	protected override async Task SaveQueryLogsAsync(IEnumerable<SerilogEFEntry> queryLogs)
	{
		// this should save the parsed query logs to the database.
		if (!queryLogs.Any()) return;

		using var db = _dbFactory.CreateDbContext();

		var marker = await GetRowMarker(db);

		// Add all entries to the context
		await db.SerilogEFEntries.AddRangeAsync(queryLogs);

		marker.RowLogId = queryLogs.Max(row => row.SourceLogId);
		db.RowLogMarkers.Update(marker);

		// Save changes to the database
		await db.SaveChangesAsync();
	}
}
```
</details>

And the `ISerilogEFQuery` implementation

<details>
  <summary>PostgresSerilogEFQuery.cs</summary>

```csharp
using Database;
using Microsoft.EntityFrameworkCore;
using SerilogBlazor.Abstractions.EFCore;

namespace Services.EFLogging;

public class PostgresSerilogEFQuery(IDbContextFactory<ApplicationDbContext> dbFactory) : ISerilogEFQuery
{
	private readonly IDbContextFactory<ApplicationDbContext> _dbFactory = dbFactory;
	public async Task<IEnumerable<SerilogEFEntry>> ExecuteAsync(string? action = null, string? objectName = null, string? sql = null, string? tag = null, int offset = 0, int limit = 50)
	{
		using var db = _dbFactory.CreateDbContext();

		var query = db.SerilogEFEntries.AsQueryable();

		// Apply filters
		if (!string.IsNullOrEmpty(action))
		{
			query = query.Where(e => e.Action == action.ToUpper());
		}

		if (!string.IsNullOrEmpty(objectName))
		{
			query = query.Where(e => e.ObjectNames.Any(name => EF.Functions.ILike(name, $"%{objectName}%")));
		}

		if (!string.IsNullOrEmpty(sql))
		{
			query = query.Where(e => EF.Functions.ILike(e.SQL, $"%{sql}%"));
		}

		if (!string.IsNullOrEmpty(tag))
		{
			query = query.Where(e => e.Tags.Any(t => EF.Functions.ILike(t, $"%{tag}%")));
		}

		// Order by timestamp descending (most recent first)
		query = query.OrderByDescending(e => e.Timestamp);

		// Apply pagination
		if (offset > 0)
		{
			query = query.Skip(offset);
		}

		query = query.Take(limit);

		return await query.ToArrayAsync();
	}
}
```
</details>

## How to get call locations

One tricky thing about logging queries effectively is knowing where in your application they're being called. This was frankly new to me, but the secret is the EF Core **TagWith** method. Simply append a `TagWith` method call to the end of your query before you execute it. In this case, I use `nameof` the component where this particular query is called. You can use any string you want. Also really useful is the fact that tags from inner/nested queries will surface together.

```csharp
using var db = DbFactory.CreateDbContext();
int clinicId = User?.CurrentClinicId ?? 0;
data = await db.Locations
  .Where(l => l.ClinicId == clinicId && l.IsActive)
  .OrderBy(l => l.Name)
  .TagWith(nameof(SelectLocation))
  .ToArrayAsync();
```

<img alt="image" src="https://github.com/user-attachments/assets/28579878-4bfb-44dc-b46a-78332d063447" />

Notice below how one method adds a query tag, and the inner method adds its own tag -- surfacing both together in the resulting log entry.

```csharp
public IQueryable<Appointment> CapacityAffectingAppointments(int locationId, DateOnly startDate, DateOnly endDate) =>
	Appointments
	.Include(a => a.Status)
	.Where(row =>
		row.LocationId == locationId &&
		row.Status!.AffectsCapacity &&
		row.Date >= startDate &&
		row.Date <= endDate)
	.TagWith(nameof(CapacityAffectingAppointments));

public async Task<DailySexSpeciesCount[]> GetDailySexSpeciesCountsAsync(int locationId, DateOnly startDate, DateOnly endDate) =>
	await CapacityAffectingAppointments(locationId, startDate, endDate)
		.Include(a => a.Patient)
		.GroupBy(a => new { a.LocationId, a.Date, a.Patient!.SexId, a.Patient.SpeciesId })
		.Select(grp => new DailySexSpeciesCount(grp.Key.LocationId, grp.Key.Date, grp.Key.SexId, grp.Key.SpeciesId, grp.Count()))
		.TagWith(nameof(GetDailySexSpeciesCountsAsync))
		.ToArrayAsync();
```

<img alt="Screenshot 2026-01-01 094706" src="https://github.com/user-attachments/assets/fa19e502-9531-4d49-b30e-0e8da0771c00" />
