- Override 
```
        public virtual Task OnViewAppearingAsync(VisualElement view)
        {
            return Task.FromResult(true);
        }

        public virtual Task OnViewDisappearingAsync(VisualElement view)
        {
            
            return Task.FromResult(true);
        }
```