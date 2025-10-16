# JustSmartEnoughPhone
An android app that means you have the apps when you need them and don't when you don't need them

```mermaid
erDiagram
	direction TB
	Location {
		string LocationGroupID PK ""  
		string CellSiteID  ""  
	}

	celltower {
		string LocationGroupID PK,FK ""  
	}

    BlockGroup {
		int id PK ""  
		string appID  ""
        boolen blocked
	}

    BlockApp {
        string appID
    }

	schedules {
		string ID PK ""  
		datetime start  ""  
		datetime end  ""  
	}

	Location||--o{celltower:"towers"


```
