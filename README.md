# BookMyTrade---PowerApps
PowerApps + SharePoint + Power Automate Integration
1️⃣ Create the Bookings list at site level (Screenshot S1)
Goal

Have a proper site-level SharePoint list called Bookings so Power Automate can trigger on it (personal lists don’t work properly for flows). 
Microsoft Learn
+1

Steps

Open a browser and go to your SharePoint Team Site (the one you’re using for this project), e.g.
https://ucccloud.sharepoint.com/sites/YourSiteName

In the left menu, click Site contents.

At the top, click + New → List. 
Microsoft Support
+1

Choose Blank list.

Name: Bookings

Description: e.g. Stores customer bookings for BookMyTrade

Click Create.

Add columns (top toolbar → + Add column):

CustomerName — Single line of text

CustomerEmail — Single line of text

TradeType — Choice (add options: Electrician, Plumber, Carpenter…)

You’ll add Tradesman (Lookup) in the next step, don’t do it yet.

StartDateTime — Date and Time

Status — Choice (Pending, Confirmed, Completed). Set default to Pending in column settings.

Screenshot S1 (what to capture)

The Bookings list in List view with the column headers visible.

If you have sample rows, that’s fine too.

Good reference to cite

Create a list in SharePoint — Microsoft Support 
Microsoft Support
+1

2️⃣ Create the Lookup column (Screenshot S2)
Goal

Link each booking to a specific Tradesmen Details row, so you can pick the tradesman in Power Apps by name and also use it in flows.

Steps

Go to your Tradesmen Details list – make sure it exists (FullName, TradeType, Location, Email, etc.).

Go back to your Bookings list.

Click the Settings ⚙️ → List settings. 
Microsoft Support
+1

Under Columns, click Create column.

Name: Tradesman

Column type: Lookup (information already on this site).

In Get information from, pick Tradesmen Details.

In In this column, pick FullName.

(Optional but nice): Tick additional fields like Email if you want them later in flows.

Click OK.

Screenshot S2

Show List Settings → Tradesman column.

The page where it shows “Get information from: Tradesmen Details” and “In this column: FullName”.

Reference

Lookup column doc (schema & behavior) 
Microsoft Learn
+1

3️⃣ Connect both lists in Power Apps (Screenshot S3)
Goal

Power Apps needs both lists as data sources.

Steps

Open Power Apps Studio (make.powerapps.com).

Open your BookMyTrade app.

In the left-hand menu, click Data (cylinder icon).

Click + Add data.

Choose SharePoint → pick your Team Site.

Select Tradesmen Details and Bookings → click Connect.

You should now see both in the Data panel.

Screenshot S3

Left side showing Data panel with two sources:

Tradesmen Details

Bookings

Reference

Connect SharePoint to Power Apps (canvas) 
Matthew Devaney
+1

4️⃣ Build the Browse screen (ScrBrowse) with search (Screenshot S4)

This is the screen where user searches for tradesmen.

Steps

Add the search box

On ScrBrowse, insert → Text input.

Rename it to TextSearchBox1.

Set its HintText (or Default) to “Search trade or location”.

Set up the gallery

Insert → Vertical gallery.

Set its Items property to:

Filter(
    'Tradesmen Details',
    IsBlank(TextSearchBox1.Text) ||
    StartsWith(Location, TextSearchBox1.Text) ||
    StartsWith(TradeType.Value, TextSearchBox1.Text)
)


Configure labels inside the gallery to show:

Title: ThisItem.FullName

Subtitle 1: ThisItem.TradeType.Value

Subtitle 2: ThisItem.Location

Filter and StartsWith are standard Power Fx functions for this. Microsoft docs say StartsWith is the correct function to test whether a string begins with another. 
Microsoft Learn
+1

Select a record and store it

On the gallery template (or a little arrow icon in the right side of the row), set OnSelect:

Set(varSelectedTradesman, ThisItem);
Navigate(ScrProfile, ScreenTransition.Fade)


This stores the clicked record in a global variable varSelectedTradesman and moves you to the Profile screen.

Screenshot S4

The screen showing TextSearchBox1, the gallery with data, and the formula bar with the Filter(... StartsWith...) formula.

References

Filter/LookUp doc (includes delegation info). 
Matthew Devaney
+1

StartsWith function doc. 
Microsoft Learn

Navigate function doc. 
Microsoft Learn
+1

5️⃣ Build the Profile screen (ScrProfile) (Screenshot S5)

Profile shows one tradesman and lets you click “Book Now”.

Steps

Insert labels and bind them to varSelectedTradesman:

Name label Text: varSelectedTradesman.FullName

TradeType label: varSelectedTradesman.TradeType.Value

Location label: varSelectedTradesman.Location

Phone label: varSelectedTradesman.Phone

Email label: varSelectedTradesman.Email

Add a Book Now button:

Text: “Book Now”

OnSelect:

Navigate(ScrBook, ScreenTransition.Fade)


You already set varSelectedTradesman in ScrBrowse, so ScrProfile just displays that record.

Screenshot S5

ScrProfile showing tradesman details and the Book Now button.

Formula bar with Navigate(ScrBook, ScreenTransition.Fade).

Reference

Navigate function & screen transitions. 
Microsoft Learn
+1

6️⃣ Build the Booking form screen (ScrBook) (Screenshot S6)

This is the core of Iteration 2 — submitting a booking to the Bookings list.

Steps

Insert the EditForm

On ScrBook → Insert → Edit form.

Set DataSource of the form to Bookings.

Set DefaultMode to FormMode.New (in properties or formula bar).

Choose fields

In the right panel, tick:

CustomerName

CustomerEmail

TradeType

Tradesman

StartDateTime

Status (or you let Status auto default to Pending).

Pre-fill the Tradesman field
So when you come from ScrProfile, it’s already selected.

Select the Tradesman DataCard.

Find its combo box control (e.g. DataCardValueX).

Set DefaultSelectedItems to:

If(!IsBlank(varSelectedTradesman), [varSelectedTradesman])


That wraps the record in a single-item table, as the property expects a table.

Add the Submit button

Insert → Button, set Text = “Submit Booking”.

Set OnSelect:

SubmitForm(EditFormBooking);
Notify("Booking submitted successfully", NotificationType.Success)


SubmitForm is the recommended way for forms to create or update records in the bound data source. 
Microsoft Learn
+1

Screenshot S6

ScrBook with the form visible and fields present.

Formula bar showing the Submit button’s OnSelect formula.

References

Canvas app forms and SubmitForm behavior. 
Microsoft Learn
+1

Full function reference (includes Notify, Navigate etc.). 
Matthew Devaney

7️⃣ Build the Power Automate flow (Screenshots S7 & S8)
Goal

Whenever a booking is created in the Bookings list, send a confirmation email.

Steps

Go to Power Automate (flow.microsoft.com).

Click Create → Automated cloud flow.

Flow name: Booking Confirmation Email.

Trigger: search for SharePoint and choose When an item is created. 
Microsoft Learn
+1

Configure trigger:

Site Address: choose your Team Site.

List Name: Bookings.

Add a new step → Action: Send an email (V2) (Office 365 Outlook). 
Microsoft Learn
+2
Microsoft Learn
+2

To: dynamic content → CustomerEmail

Subject: e.g.
Your BookMyTrade booking with @{triggerOutputs()?['body/Tradesman/DisplayName']}
(or just insert the Tradesman field from dynamic content UI)

Body: write a simple template, e.g.:

Hi @{CustomerName},

Your booking has been received.
Tradesman: @{Tradesman}
Date/Time: @{StartDateTime}

Thank you for using BookMyTrade.

Click Save.

Go back to Power Apps, submit a booking, then return to Power Automate and check Run history — it should show “Succeeded”.

Screenshot S7

Trigger configuration: “When an item is created” with your Site Address and Bookings list selected.

Screenshot S8

“Send an email (V2)” action configured, with CustomerEmail in the To field and dynamic content in Subject/Body.

References

Official SharePoint triggers doc (When an item is created). 
Microsoft Learn
+1

Office 365 Outlook connector (Send an email V2). 
Microsoft Learn
+2
Microsoft Learn
+2

8️⃣ Evidence: Confirmation email (Screenshot S9)
Steps

Submit a test booking from Power Apps (fake name/email).

Open the Outlook inbox of the email address you used.

Confirm:

The email arrived.

Subject looks correct.

Body shows the details.

Screenshot S9

Outlook window with the confirmation email opened.

Make sure you can see:

Subject line (e.g. “Booking Confirmation – BookMyTrade”),

Customer name,

Tradesman name,

Date/time.

You can then write 2–3 lines under it in your doc as:

“This screenshot shows the confirmation email generated by Power Automate when a new booking is created, demonstrating that the end-to-end integration between Power Apps, SharePoint Lists, and Power Automate is working correctly.
