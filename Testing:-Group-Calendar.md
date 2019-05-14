## Group Calendar Tests
Group - 01 | Group - Calendar <br />
Group - 02 | Group - Calendar Events <br />
<br />
<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Group - 01</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Calendar</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Event calendar for the group showing all created events.</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, group exists</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to Group Profile</li>
                <li>Click the Calendar navbar tab</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>The calendar will load for the current group</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>None</td>
    </tr>
</table>
<br /><br />

<br />
<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Group - 02</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Calendar Events</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Calendar of events for the group</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, group exists</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to Group Profile</li>
                <li>Click the Calendar navbar tab</li>
                <li>Click Previous Month to check previous</li>
                <li>Click Next Month to check next</li>
                <li>Select a random date</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>it will display previous month if the user clicked Previous Month. It will display next month if the user clicked Next Month. If there is an event on the selected date, it will display a box containing all the information of this event. If there are more than one event on the selected date, it will display the events by adding order, the newly added event will be on the top. If there is no event on the selected date, it will display "There is no event for this date".</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>None</td>
    </tr>
</table>
<br /><br />