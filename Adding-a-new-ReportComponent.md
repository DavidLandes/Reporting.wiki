### Before you start...
- A `ReportComponent` should be an element of a report that can be converted directly into HTML.
- A `ReportComponent` that acts as a container should only hold other report components.
- `ReportComponent.ToHtml()` should generate **ALL** HTML code for the `ReportComponent` using `Reporting.Tag` and the provided Methods.

### Steps:
1. Make sure the new class inherits `ReportComponent`.
1. Make sure there is a default constructor, with no parameters. 
    - If there are properties that need to be set, make sure they have default values and necessary getters/setters
1. To properly serialize, add `[XmlInclude(typeof(MyNewReportComponentClass))]` to the top of `Report.cs` along with the other similar lines of code.