Qlik Sense Script – Email KPI Report

This repository contains a Qlik Sense load script that generates and formats KPI reports in HTML tables, encodes file paths, and prepares output for email delivery.

🔹 Features

Encoding function (Encode) to safely transform file paths and parameters for web/email usage.

Dynamic connection string to Qlik Web Connectors (QWC).

HTML Email Output generation with tables styled via inline CSS.

KPI Reporting comparing:

Yesterday vs. Previous Year

Orders (B2C, B2B, Partners)

Total Order Counts

Handles null values gracefully with conditional expressions.

🔹 Main Components
1. Encode Subroutine
sub Encode(vEncodeMe, vEncoded)
  let vEncoded = replace(replace(replace(replace(replace(replace(replace(
    vEncodeMe,
    ':', '%3a'), 
    '/', '%2f'), 
    '?', '%3f'), 
    '=', '%3d'), 
    '\', '%5c'), 
    '@', '%40'), 
    ' ', '+');
end sub


Replaces special characters with URL-safe encodings.

Used for encoding file paths and parameters in the email content.

2. Connection & File Variables
let vQwcConnectionName = 'lib://GenericWeb (info_iq3693)';
let vEmailFile = 'C:\Users\iq3693\EMailOutput.html';
call Encode(vEmailFile, vEmailContent);


Defines the Qlik Web Connector connection string.

Sets the local path of the email output HTML file.

3. HTML Table for KPIs
LET vDetailsTable = '<style>table , th{background-color:rgb(255,255,200);}, td {border: 1px solid black; border-collapse: collapse;}</style>';
LET vDetailsTable = vDetailsTable&'<table cellpadding=6><tr>';
LET vTitle = '<h1>KPIs for Yesterday vs Previous Year</h1>';
LET vDetailsTable = vDetailsTable&'<th>Date</th><th>Orders</th><th>SG B2C Orders</th><th>U + BOB + Partners</th><th>Major B2B Orders</th><th>Πλήθος Παραγγελιών</th>';


Creates a styled HTML table with KPI headers.

Dynamically fills table rows with values from Qlik tables (ordershtml, b2cordershtml, youbobpartordershtml, etc.).

🔹 Example Output

An HTML email report showing daily KPIs.

Highlighted sections for Orders, B2C, B2B, Partners, and Totals.

Greek and English field names supported.

🔹 Requirements

Qlik Sense Enterprise or QlikView environment.

Qlik Web Connectors (QWC) configured.

Access to source tables:

ordershtml

b2cordershtml

youbobpartordershtml

🔹 Usage

Copy the script into your Qlik Sense / QlikView load script editor.

Update the following variables:

vQwcConnectionName → your Qlik Web Connector connection.

vEmailFile → file path for output HTML.

Reload the app.

The HTML file will be generated and ready for sending as an email.

🔹 License

This project is provided as-is for educational and operational use in Qlik Sense. Adapt and customize it based on your environment.
