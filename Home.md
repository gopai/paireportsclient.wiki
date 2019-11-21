# Wikis
[Login Documentation](https://github.com/gopai/paireportsclient/wiki/Login-Documentation)

[Report API Documentation](https://github.com/gopai/paireportsclient/wiki/Report-API-Documentation)

## paireportsclient
The paireportsclient contains an executable JAR that can be used to automate report downloads. 

A user can setup scripts with their username, password, a report GUID, and a destination and it will retrieve the report and save it as a CSV file. 

The JAR also has a command line interface that can help retrieve GUIDs, run basic queries, or manually run reports with custom filtering.

### Standard Execution
To execute the jar you need to provide several arguments with their corresponding flags. 
Quotation marks are necessary if there are spaces or special characters in the argument being passed in.

* `-u "Username"`
* `-p "Password"`
* `-guid "GUID"` - The GUID of the desired report.
* You have 2 output options -
     * `-path "Path"` - The desired directory to save the CSV to.
     * `-o` - This will push the CSV to the default output for scripting purposes.

The jar signature has the form
```
     java -jar PAIReportDownloader.jar -u "Username" -p "Password" -guid "GUID" -path "C:\DesiredPath"
```
or
```
     java -jar PAIReportDownloader.jar -u "Username" -p "Password" -guid "GUID" -o
```

### Interactive mode
An alternative to the standard execution, a user can give it the interactive mode flag `-i` and it will start a command line interface for running reports, queries, or a tool to help retrieve GUIDs and form the JAR signatures for you.

You can either enter user credentials and the interactive mode flag
```
     java -jar PAIReportDownloader.jar -u "Username" -p "Password" -i
```
or you can use just the interactive mode flag and you will be prompted for your credentials
```
     java -jar PAIReportDownloader.jar -i
```

Once in interactive mode there are prompts for all the actions available.

The available actions follow this flow chart
![](https://github.com/gopai/paireportsclient/blob/master/PAIReportDownloader_InteractiveModeFlowChart%20(1).png)