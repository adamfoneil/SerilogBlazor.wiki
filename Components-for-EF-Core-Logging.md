The default log view experience offered here in [SerilogGrid.razor](https://github.com/adamfoneil/SerilogBlazor/blob/master/SerilogBlazor.RCL/SerilogGrid.razor) is general purpose. When you need to inspect/debug EF Core query activity, some limitations of this view become apparent. See [issue 52](https://github.com/adamfoneil/SerilogBlazor/issues/52). To address this, I added a couple new components viewing SQL, parameters, affected objects, and call locations.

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

