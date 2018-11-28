- Usage:
```
async Task NavigationToPage<TViewModel>(bool animatte = true) where TViewModel : BaseViewModel
async Task NavigationToPage<TViewModel>(object parameter, bool animatte = true) where TViewModel : BaseViewModel
async Task NavigationToPopup<TViewModel>(bool animatte = true) where TViewModel : BaseViewModel
async Task NavigationToPopup<TViewModel>(object parameter, bool animatte = true) where TViewModel : BaseViewModel
async Task NavigationToPreviousPage(bool animate = true)
```
- Example:
```
await NavigationToPage<AES_MainViewModel>();
```