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

The other low-level piece of this is [ISerilogQuery.cs](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.Abstractions/EFCore/ISerilogEFQuery.cs). Different Serilog implementations will execute queries in different ways, so I specify an interface only for this. I'll show my implementation below. Your implementation gets [injected in the SearchBar component](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.RCL/EFCore/EFSearchBar.razor#L2). When you execute a search, the underlying query is run, and the results are "broadcast" [via event](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.RCL/EFCore/EFSearchBar.razor#L125) to any listening components. This is how the grid view gets updated.

