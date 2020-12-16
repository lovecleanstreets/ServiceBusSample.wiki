# Introduction

You can use the [Azure Service Bus Messaging](https://docs.microsoft.com/en-gb/azure/service-bus-messaging/)  to integrate into Love Clean Streets.

This is a two way integration, you can use it to receive reports from Love Clean Streets and to provide an update.

## Basic Architecture

When a report is added or updated information to placed upon the service bus. The message will live for 10 days or until it is removed.

Reports created or update in any of the Love Clean Streets websites or apps are posted to the service bus, along with updates from the admin panel.

Each local authority has it own queue, which is filtered for that authority and can only be accessed by the local authority.  Authentication details are provided as required. 

When a local authority wants to update a report they place a message on the incoming queue, this is picked up by the love clean streets service and the report is updated as required. 

The message is XML format, the content for the outgoing and incoming messages are different.  

We have different queues and implementations for test and live Love Clean Streets deployments.

## How do I receive messages from the Service Bus?

This depends on your consuming platform, examples in various languages are provided from [Microsoft](https://docs.microsoft.com/en-gb/azure/service-bus-messaging/service-bus-samples).   

Your receiving code should subscribe the topic https://mediaklik.servicebus.windows.net/testreports/{subscription-name} with the authentication information supplied. 

### Outgoing Messages

These are sent when a report is created in Love Clean Streets.

```XML <?xml version="1.0" encoding="utf-16"?>
<Report xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <ReportItemId>d9b447e7-2bea-49b2-b748-45ad5cf64331</ReportItemId>
  <ReportId>1d12f36f-f6a4-6887-9529-1c65e349d0a6</ReportId>
  <ReportLocation>Some address with post code</ReportLocation>
  <Latitude>43.022150319894833</Latitude>
  <Longitude>-2.1521639974013</Longitude>
  <ReportUrl>https://lovecleanstreets.com/reports/report/1d12f36f-f6a4-6887-9529-1c65e349d0a6</ReportUrl>
  <ImageUrl>https://api.mediaklik.com/images/d9b557e7-2bea-49b2-b748-45ad5cf64331</ImageUrl>
  <Description>Description which has been entered by the end user</Description>
  <Tags />
  <Status>Unknown</Status>
  <StatusId>1</StatusId>
  <IsComplete>false</IsComplete>
  <CompleteDate>0001-01-01T00:00:00</CompleteDate>
  <CreatedByEmail>email@bbits.co.uk</CreatedByEmail>
  <CreatedDateTime>2020-12-16T10:39:03.94</CreatedDateTime>
  <Approved>false</Approved>
  <JobCode>2135621</JobCode>
  <LocalAuthority>Wirral District</LocalAuthority>
  <LocalAuthorityId>297</LocalAuthorityId>
  <WardName>Wallasey Ward</WardName>
  <AssignedToDate>0001-01-01T00:00:00</AssignedToDate>
  <CategoryName>Community Clean Up</CategoryName>
  <CategoryId>12577</CategoryId>
  <CategoryIntegrationCode />
  <Easting>329710.67121861712</Easting>
  <Northing>392228.065913632</Northing>
  <ActivityId>0</ActivityId>
  <ExtraQuestions />
</Report>
```
A C# representation of the above XML is available [here](https://github.com/lovecleanstreets/ServiceBusSample/wiki/C%23-Post-Report-Class)
### What information is posted?

All the data collected when a user creates a report plus other information which is added as part of the creation process.

This includes the local authority name, ward name, notes, category name, geocoded address, latitude, longitude, easting, northing, extra questions, date / time the report was created and who created it. 

### When does this happen?

The report information is posted to the service bus as the last action in the create report process and will be ready to be received from the service within a few seconds of being posted. 

## How do I sent updates to Love Clean Streets?

Updates are placed on the incoming service bus queue https://mediaklik.servicebus.windows.net/testincoming, the Love Clean Streets service will then process them within a few seconds of being received. 

### What about validation?  

Due to the nature of service bus architecture you cannot get instant validation feedback on your message. All incoming message are validated and logged, invalid messages are not processed. 

### Incoming Messages

The format is similar to the outgoing message.

```XML
<?xml version="1.0" encoding="utf-8"?>
<ClientReportItem
xmlns:i="http://www.w3.org/2001/XMLSchema-instance"
xmlns="http://schemas.datacontract.org/2004/07/LoveCleanStreets.Contracts.ServiceBus">
<CategoryId>1</CategoryId>
<EmailAddress>email@bbits.co.uk</EmailAddress>
<DateTimeRecorded>2009-09-26T20:11:00.3705066+01:00</DateTimeRecorded>
<Description>Description</Description>
<ImageData>/9j/4AAQSkZJRgABAQA...ooAKKKKACiiigD/2Q==</ImageData>
<ImageUrl i:nil="true" />
<Latitude>55.3435</Latitude>
<Longitude>-4.53</Longitude>
<NotifyEmail>true</NotifyEmail>
<ReportId>00000000-0000-0000-0000-000000000000</ReportId>
<ReportItemId>00000000-0000-0000-0000-000000000000</ReportItemId>
<ResponseRequired>true</ResponseRequired>
<StatusId>1</StatusId>
<URPN>1234567890</URPN>
<AssignedTo>ian@bbits.co.uk</AssignedTo>
<Tags xmlns:a="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
<a:string>tag1</a:string>
<a:string>tag2</a:string>
<a:string>tag3</a:string>
</Tags>
<Completed>true</Completed>
<CompletedDate>2009-09-26T20:11:00.3705066+01:00</CompletedDate>
<Approved>true</Approved>
<JobName>This is the job name</JobName>
<Easting>538261</Easting>
<Northing>173322</Northing>
</ClientReportItem>

```

A [C# class sample is provided here.](https://github.com/lovecleanstreets/ServiceBusSample/wiki/C%23-Incoming-Message)

### Do I have to supply all the information for the update?

No, the only item you have to provide is the reportId.  This is how the reports are updated. Every update does create an update which is viewable within the admin panel. So it is best advice to provide an description for the update.

### What about status or completing a report?

You can set the [Status Id](https://github.com/lovecleanstreets/ServiceBusSample/wiki/Status-Codes) for a report and / or the completion flag with a completed date time as part of your update.

## Will the reporting user see the update?

This depends on how you have setup Love Clean Streets.   You can set the system so that the reporting user can see all updates on their own reports, email support if you want this switching on. 

If you don't have all updates visible enabled you can approve individual updates which the end user will then see, please note approving the update will automatically approve the report for public viewing, so caution should be used before approving all reports and updates.


# Other message formats?

Q: Can I post / receive information in other formats? 
A: At the present time all information is XML. 
