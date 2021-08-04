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

### Using callback event from SimpleProgressBar
SimpleProgressBar notifies these follwing events 
start, progress and completed with SimpleProgressBarListener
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


