Entity relationship
```mermaid
erDiagram
	dataset {
		String url
	}

	headers {
		String[] column_name  ""  
	}

	row {
		int id  ""  
		double x  ""  
		double y  ""  
		double z  ""  
	}

	user||--||dataset:"loads"
	dataframe||--||dataset:"ingests"
	dataframe||--|{headers:"contains"
	currDataDisplayed||--||dataframe:"Slices"
	currDataDisplayed||--||rows:"parses"
    rows||--|{row: "contains"
    user||--|| axes: "sets"
    axes||--||currDataDisplayed: "determines"

    user||--|| chart : "sees"
    chart||--|| rows : "consumes"

```
Design good
```mermaid
flowchart TD
        start(("Start"))
        start --> view["User View"]
        view-- Button Pressed --> loadButton(["Load Button"])
        loadButton-- File selected --> model
        model-- Error loading dataset --> error
        error["Error Popup"]-- Popup closed --> view

        model@{ shape: cyl, label: "Model" }

        model-- Render new visualization --> render
        render["Render Chart3D"]-- Update View with new chart --> view
        view-- Button Pressed-->changeDim["Change Dimension Button"]
        changeDim-- Dimension selected-->model
        model-- Error changing dimension -->error
```
Design okay 
```mermaid 
flowchart TD
        start(("Start"))
        start --> view["User View"]
        view-- Button Pressed --> loadButton(["Load Button"])
        loadButton --> load{"Error?"}
        load-- Error message --> error
        error["Error Popup"]-- Popup closed --> view
        model@{ shape: cyl, label: "Model" }
        load-- Dataset loaded --> model
        model-- Render new visualization --> render
        render["Render Chart3D"]-- Update View with new chart --> view
        view-- Button Pressed-->changeDim["Change Dimension Button"]
        changeDim-->dimChange{"error?"}
        dimChange-- Error message -->error
        dimChange-- Change Dimensions -->model
```

Design bad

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