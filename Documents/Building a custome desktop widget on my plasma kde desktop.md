- You log into KDE.
    
- Plasma Shell loads your widget.
    
- The widget requests today's tasks.
    
- The server returns JSON.
    
- JavaScript parses the response.
    
- QML updates the displayed task list.
    
- A timer periodically checks for changes.

## **Creating metadata file**

```json
{
	"KPlugin": {
		"Id": "com.takaki.tasklab",
		"Name": "TaskLab",
		"Description": "My first KDE Plasma widget",
		"Icon": "view-list-text",
		"Category": "Utilities",
		"Version": "0.1.0"
},
"KPackageStructure": "Plasma/Applet",
"X-Plasma-API": "declarativeappletscript",
"X-Plasma-MainScript": "ui/main.qml"
}
```

| Property              | Purpose                                                    |
| --------------------- | ---------------------------------------------------------- |
| `Id`                  | Unique identifier that Plasma uses to identify your widget |
| `Name`                | Name displayed in KDE's widget browser                     |
| `KPackageStructure`   | Declares that the package is a Plasma applet               |
| `X-Plasma-API`        | Specifies the QML-based widget engine                      |
| `X-Plasma-MainScript` | Tells Plasma which QML file to load                        |

## **Writing main.qml**

QML : he primary user interface markup language used to design and build widgets, applets, panels, and full desktop shells

```qml
import QtQuick 2.15
import QtQuick.Layouts 1.15

import org.kde.plasma.plasmoid 2.0
import org.kde.plasma.components 3.0 as PlasmaComponents

Item {
    id: root

    Plasmoid.preferredRepresentation: Plasmoid.fullRepresentation

    Plasmoid.fullRepresentation: Item {
        Layout.preferredWidth: 350
        Layout.preferredHeight: 200

        Column {
            anchors.centerIn: parent
            spacing: 10

            PlasmaComponents.Label {
                text: "Today's Tasks"
                font.pixelSize: 24
                font.bold: true
            }

            PlasmaComponents.Label {
                text: "Hello from my first widget!"
            }
        }
    }
}
```

`id: root` gives this particular object an identifier that other QML expressions in the component can reference.

```bash
kpackagetool5 --type Plasma/Applet --install /data/Projects/plasma-tasklab/package  
Successfully installed /data/Projects/plasma-tasklab/package
```
=> This command makes it ready for the user to use

```bash
plasmawindowed com.takaki.tasklab
```
=> This command actually does it

```bash
ListModel {
    id: tasksModel

    ListElement {
        title: "Study Go"
        completed: false
    }

    ListElement {
        title: "Work on Explain Back"
        completed: true
    }

    ListElement {
        title: "Review Linux networking"
        completed: false
    }
}
```

`
`tasksModel.count` => returns 3 in this above case
`taskModel.get(0).title` => "Study GO" 
`taskModel.append({title: "Read a bool", completed:false})` => add new task


## **Loading tasks from local json file**

In my case, use Python for reading data and put tasks in to "tasks.json"
```python
import json
from datetime import date
from pathlib import Path

# 1. Locate the JSON file
TASK_FILE = Path(__file__).resolve().parent.parent / "tasks.json"

# 2. Read its contents
content = TASK_FILE.read_text(encoding="utf-8")

# 3. Convert JSON text into Python objects
data = json.loads(content)

# 4. Determine today's date
today = date.today().isoformat()

# 5. Select today's tasks
today_tasks = [
    task
    for task in data["tasks"]
    if task["date"] == today
]

# 6. Convert the results back into JSON text
print(json.dumps(today_tasks, ensure_ascii=False))
```

```
Timer {
    id: refreshTimer

    interval: 5000
    running: true
    repeat: true

    onTriggered: {
        root.loadTasks()
    }
}
```

Timer does polling and every 5 secs it triggers the func, in this case, loadTasks()