# ViewModel

Our view models consist of:
- **_arpViewModel_**
- _**DashboardViewModel**_
- _**DNSScanViewModel**_
- _**MainWindowViewModel**_
- _**PortScanViewModel**_
- _**SettingsViewModel**_
- _**tracerouteViewModel**_
- _**udpScanViewModel**_
- _**whoisViewModel**_

## Breakdown
Each ViewModel holds the properties required for each individual view. This means each ViewModel is responsible for managing the UI (user interface) for a specific class. All of our view models use `CommunityToolkit.Mvvm`to be able to use:

- ObservableCollection: This is a collection of objects that can be observed for changes. This allows the UI to be updated automatically when the data in 
  the collection changes.
- INavigationAware: This interface allows the PortScanViewModel class to be notified when it is navigated to or from. This allows the class to initialize 
   or clean up its data as needed.

If we take one of our view models as an example (in this case PortScan):

### Example of PortScan
```cs
namespace NetInspectApp.ViewModels
{
    public partial class PortScanViewModel : ObservableObject, INavigationAware
    {

        private ObservableCollection<PortScanResult> _results;

        public ObservableCollection<PortScanResult> Results
        {
            get => _results;
            set => SetProperty(ref _results, value);
        }

        private double _progress;
        public double Progress
        {
            get => _progress;
            set => SetProperty(ref _progress, value);
        }

        public void OnNavigatedTo()
        {
            Results = new ObservableCollection<PortScanResult>();
        }

        public void OnNavigatedFrom()
        {
        }
    }
}

```

We can notice that `private ObservableCollection<PortScanResult> _results;` is a collection of port scan results so that we can add these back into our ViewModel data grid under our XAML code. The majority of our view models follow similar principles to this one, the one difference is the use of the progress value, this is used to store progress data to create an intermediate progress bar. 