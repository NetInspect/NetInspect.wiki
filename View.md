# View
Our views are where we store our **_Pages_**. In our application, we have the following pages:
- **_arpPage_**
- _**DashboardPage**_
- _**DNSScanPage**_
- _**MainWindowPage**_
- _**PortScanPage**_
- _**SettingsPage**_
- _**traceroutePage**_
- _**udpScanPage**_
- _**whoisPage**_

## Breakdown
Each page consist of two portions the `xaml` and `xaml.cs` the former is our way to design and physically display our page the latter is our backend application code, for instance where we create our `button_click` events.

Excluding the per basis code needed for each page depending on its purpose the bases of each page consist of a partial class definition, this is so we can use our ViewModel to bring in data that we will need to use, in conjunction with `INavigableView` to provide navigation functionality. We also set the ViewModel = to the ViewModel so we can update our data grids with results seamlessly. An example of all this can be seen below:

### Example DNS Page

```csharp
public partial class DNSScanPage : INavigableView<ViewModels.DNSScanViewModel>

public ViewModels.DNSScanViewModel ViewModel { get; }

public DNSScanPage(ViewModels.DNSScanViewModel viewModel)
{
    ViewModel = viewModel;
    DataContext = ViewModel;
    InitializeComponent();
}
```