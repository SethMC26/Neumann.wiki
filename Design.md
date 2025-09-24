Design 

```mermaid
stateDiagram-v2
    no_viz : No dataset loaded
    loaded : Dataset Loaded
    
    viz : Visualization
    #[*] --> ViewController
    #ViewController --> Model
    State ViewController {
        loadButton: Load File Button
        changeDim: Change Dimension Button
        userView: User view
        error: Error popup
        [*] --> userView
        
        userView --> loadButton: Button Press
        loadButton --> error: Error loading
        userView --> changeDim: Button Press
        changeDim --> error: Error rendering
        error --> userView: User exits popup
    }
    state loadFork <<fork>>
    
    loadButton--> loadFork
    loadFork --> loaded: Dataset Succesfully loaded
    loadFork --> no_viz: error
    loadFork --> error: error

    state dimFork <<fork>>
    changeDim --> dimFork
    dimFork --> viz
    dimFork --> loaded
    Model --> userView: Update View on state change 

    State Model {
        [*] --> no_viz

        loaded --> viz: Render Success
        viz --> viz: re-render dimensions
    }
```