## Group Settings Edit Events Tests
Group - 09 | Group - Settings - Edit Events<br />
Group - 10 | Group - Settings - Edit Events - Back Button<br />
Group - 11 | Group - Settings - Edit Events - Delete Button<br />
Group - 12 | Group - Settings - Edit Events - Add Events Button & Page<br />
<br />
<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Group - 09</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Settings - Edit Events</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Group Events Editing Page</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Group exists, User is the current Group admin</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Group Profile</li>
                <li>Click the settings tab in the navbar</li>
                <li>Click Edit Events button</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>All group events will be shown in order of creation. </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>None</td>
    </tr>
</table>
<br /><br />

<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Group - 10</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Settings - Edit Events - Back Button</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Back button in the Edit Events page for groups</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Group exists, User is the current Group admin</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Group Profile</li>
                <li>Click the settings tab in the navbar</li>
                <li>Click Edit Events button</li>
                <li>Click the Go Back button</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>User is returned to the group settings page. </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>None</td>
    </tr>
</table>
<br /><br />

<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Group - 11</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Settings - Edit Events - Delete Button</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Delete button on each of the events displayed in the edit events page of group settings.</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Group exists, Current user is group admin, Group has at least 1 event listed.</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Group Profile</li>
                <li>Click the settings tab in the navbar</li>
                <li>Click Edit Events button</li>
                <li>Click the Delete button under one of the events</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>Page reloads and the event is no longer listed </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>None</td>
    </tr>
</table>
<br /><br />

<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Group - 12</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Settings - Edit Events - Add Event Button & Page</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Add Event page inside of the group settings</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Group exists, User is the current Group admin</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Group Profile</li>
                <li>Click the settings tab in the navbar</li>
                <li>Click Edit Events button</li>
                <li>Click the Add Event button</li>
                <li>Fill in all fields</li>
                <li>Click the Submit button</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>User is returned to the Edit Events page and the event has been added to the list. </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>All fields are required so any empty field will give a visual error on the page telling you it is required. Additionally if the date is not an actual date it will throw a visual error. </td>
    </tr>
</table>
<br /><br />