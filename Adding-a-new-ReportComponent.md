### Steps:
1. Make sure the new class inherits `ReportComponent`.
1. Make sure there is a default constructor, with no parameters. 
    - If there are properties that need to be set, make sure they have default values and necessary getters/setters
1. To properly serialize, add `[XmlInclude(typeof(MyNewReportComponentClass))]` to the top of `Report.cs`