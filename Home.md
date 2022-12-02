## Intro on the CAML Designer
CAML (Collaborative Application Markup Language) is an XML-based query language that helps you querying lists and libraries in any version of SharePoint since SharePoint 2003. 
This tool offers you following functionality:
- you can build CAML queries for single lists and document libraries
- beside the pure CAML queries, you can also get code snippets for the server-side object model, the .NET client-side object model, the JavaScript client-side object model and last but not least code snippets when working with REST.

You can connect to SharePoint Online, SharePoint 2019, SharePoint 2016 and SharePoint 2013 through the Client Object model. For the older versions of SharePoint you have to connect through the Web Services of SharePoint. 

## Start screen of the CAML Designer
This is the start screen:
![Caml Designer](https://github.com/karinebosch/CAML-Designer/blob/main/Images/Caml%20Designer.png)


## Connect to your SharePoint site
Click on the connection button in the right upper corner of the form:
![Caml Designer - Menu bar](https://github.com/karinebosch/CAML-Designer/blob/main/Images/Caml%20Designer%20-%20menu%20bar.png)

This will open the connection form. Fill out the URL to your SharePoint site.

If you choose SharePoint 2016, SharePoint 2013 or SharePoint Online, you will connect through the Client Object model. If you choose an older version of SharePoint you will connect through the Web Services of SharePoint. You can choose to connect with your current credentials, or with another username and password.

If you click the O365 button, you will have to fill out a username and password to be able to connect.

![Connection form](https://github.com/karinebosch/CAML-Designer/blob/main/Images/Connection%20form.png)

When you enter a URL, a small pre-check is done. If you entered a wrong URL, meaning a URL that can’t be found by the CAML Designer, you get following error message:
<image>

If you enter credentials that cannot be accepted by the SharePoint site you want to access, you get the following error message:
<image>


Click the connect button to connect the Caml Designer to your SharePoint site. All lists and libraries will be listed at left side of the form.
![Lists in site](https://github.com/karinebosch/CAML-Designer/blob/main/Images/Open%20site.png)
