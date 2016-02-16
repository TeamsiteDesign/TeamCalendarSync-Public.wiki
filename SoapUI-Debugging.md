## Purpose
Sometimes it is helpful to recreate Exchange errors outside of Team Calendar Sync.  This tutorial will show you how to setup a SoapUI project for testing Exchange Web Services.

* Download and install the open source (free) version of SoapUI: 
https://www.soapui.org/downloads/latest-release.html

* Open SoapUI.  Create a new Soap project by clicking the "SOAP button" 

* Enter the Exchange Web Service WSDL Url (we are using Office 365 in this tutorial)

![](https://raw.githubusercontent.com/TeamsiteDesign/TeamsiteCalendarSync-Public/master/TeamsiteCalendarSync-Public/images/soapui/soap_project_1.png)

* You will be prompted for your credentials.  You might need to enter them multiple times.  I had to enter them 3 times while creating this tutorial.

​![](https://raw.githubusercontent.com/TeamsiteDesign/TeamsiteCalendarSync-Public/master/TeamsiteCalendarSync-Public/images/soapui/soap_project_2.png)

* After the WSDL is imported you will see your new project in the navigator.  You can select from many operations in the list.

​![](https://raw.githubusercontent.com/TeamsiteDesign/TeamsiteCalendarSync-Public/master/TeamsiteCalendarSync-Public/images/soapui/soap_project_3.png)

* Right-click on the desired operation and select "Create Request"

​![](https://raw.githubusercontent.com/TeamsiteDesign/TeamsiteCalendarSync-Public/master/TeamsiteCalendarSync-Public/images/soapui/ews_request_1.png)

* Enter the Exchange Web Service Url as the endpoint.  I'm using the Office 365 endpoint in this tutorial.

​![](https://raw.githubusercontent.com/TeamsiteDesign/TeamsiteCalendarSync-Public/master/TeamsiteCalendarSync-Public/images/soapui/ews_request_2.png)

* Paste in your XML request.  The XML you can get from the "Error Reports" within Team Calendar Sync.  If you have been working with support I might also provide you with some example XML.

​![](https://raw.githubusercontent.com/TeamsiteDesign/TeamsiteCalendarSync-Public/master/TeamsiteCalendarSync-Public/images/soapui/ews_request_3.png)

* Setup your authentication for the request.

​![](https://raw.githubusercontent.com/TeamsiteDesign/TeamsiteCalendarSync-Public/master/TeamsiteCalendarSync-Public/images/soapui/ews_request_4.png)

* Click the "Play" button to run the request.  The response XML will appear on the right side.

​![](https://raw.githubusercontent.com/TeamsiteDesign/TeamsiteCalendarSync-Public/master/TeamsiteCalendarSync-Public/images/soapui/ews_request_5.png)