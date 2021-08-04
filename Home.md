# Dev. guide.
Welcome to the simpleprogressbar wiki!

## How to
### Basic Usage
   Simply replace ProgressBar with SimpleProgressBar

#### FROM
```
    ProgressBar progressBar = new ProgressBar(shell, SWT.NONE);
    .
    .
    progressBar.setSelection(...)
    progressBar.setSelection()..

```

#### TO
```
    SimpleProgressBar progressBar = new SimpleProgressBar(shell, SET.NONE);
    .
    .
    progressBar.setSelection(...)
    progressBar.setSelection()..
```

### Callback 
SimpleProgressBar notifies these following events:
**started**, **progress** and **completed** with SimpleProgressBarListener
```
public abstract class SimpleProgressBarListener {
    
    private String className = SimpleProgressBarListener.class.getSimpleName();
    
    public SimpleProgressBarListener() {
        
    };
    
    public void started() {
        System.out.format("# Started: %s@%s\n", className,  hashCode());                
    }
    
    public void progress(ProgressData progressData) {
        System.out.format("# Progress: %s@%s %s\n", className, hashCode(), progressData);                
    }
    
    public void completed() {
        System.out.format("# Completed: %s@%s\n", className,  hashCode());                
    }
}

```

### Callback example
```
SimpleProgressBar simpleProgressBar = new SimpleProgressBar(shell, SWT.NONE, new SimpleProgressBarListener() {
    @Override
    public void completed() {
        System.out.println("Completed: " + simpleProgressBar.hashCode());                
        simpleProgressBar.reset();
    }
});            
```
