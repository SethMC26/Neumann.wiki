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
    axes {
        x String "header"
        y String "header"
        z String "header"
    }
	user||--||filepicker:"Presses Button"
    filepicker||--||iCloud: "Gets File URL"
    filepicker||--||localFileSystem: "Gets File URL"
    iCloud||--o{dataset: "Stores"
    localFileSystem||--o{dataset: "Stores"
	dataframe||--||dataset: "loads"
	dataframe||--|{headers:"Contains"
	currDataDisplayed||--||dataframe:"Slices"
	rows||--||currDataDisplayed:"Parses"
    rows||--|{row: "Contains"
    user||--|| axes: "Sets"
    axes||--||currDataDisplayed: "Determines"
    chart||--|| rows : "Consumes"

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
        loadButton-- File selected --> ingest["Load and Parse dataset"]
        ingest-- Store data and headers --> model
        model-- Unexpected Error --> error
        error["Error Popup"]-- Popup closed --> view

        model@{ shape: cyl, label: "Model" }

        render["Render Chart3D"]-- Update View with new chart --> view
        view-- Button Pressed-->changeDim["Change Dimension Button"]
        changeDim-- Change charted axis-->model


        model-- Render new visualization --> render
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