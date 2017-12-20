Follow the steps bellow after adding a new [Window (WPF)](https://docs.microsoft.com/en-us/dotnet/api/system.windows.window) to your project.

### Modifying the XAML file
- Open up `MyWindow.xaml`
- Change the parent class to **BaseWindow**:
  - Add a reference to the Windows namespace: `xmlns:windows="clr-namespace:GM.WPF.Windows;assembly=GM.WPF"`
  - Replace the opening tag `<Window ...` with `<windows:BaseWindow ...`
- [optional] If you have a ViewModel, add this attribute to the opening tag: `d:DataContext="{d:DesignInstance Type=local:MyWindowViewModel, IsDesignTimeCreatable=True}"`