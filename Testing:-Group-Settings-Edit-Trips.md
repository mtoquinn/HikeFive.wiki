## Group Settings Edit Trips Tests
Group - 05 | Group - Settings - Edit Trips<br />
Group - 06 | Group - Settings - Edit Trips - Back Button<br />
Group - 07 | Group - Settings - Edit Trips - Delete Button<br />
Group - 08 | Group - Settings - Edit Trips - Add Trip Button & Page<br />
<br />
<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Group - 05</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Settings - Edit Trips</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Edit trips page inside group settings</td>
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
                <li>Click Edit Trips button</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>All group trips will be shown in order of creation. </td>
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
        <th ALIGN=LEFT>Group - 06</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Settings - Edit Trips - Back Button</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Back button in the Edit trips page for groups</td>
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
                <li>Click Edit Trips button</li>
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
        <th ALIGN=LEFT>Group - 07</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Settings - Edit Trips - Delete Button</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Delete button on each of the trips displayed in the edit trips page of group settings.</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Group exists, Current user is group admin, Group has at least 1 trip listed.</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Group Profile</li>
                <li>Click the settings tab in the navbar</li>
                <li>Click Edit Trips button</li>
                <li>Click the Delete button under one of the trips</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>Page reloads and the trip is no longer listed </td>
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
        <th ALIGN=LEFT>Group - 08</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Group - Settings - Edit Trips - Add Trip Button & Page</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Add trip page inside of the group settings</td>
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
                <li>Click Edit Trips button</li>
                <li>Click the Add Trip button</li>
                <li>Fill in all fields</li>
                <li>Click the submit button</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>User is returned to the Edit Trips page. </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>All fields are required so any empty field will give a visual error on the page telling you it is required. Additionally if the date is not an actual date it will throw a visual error. </td>
    </tr>
</table>
<br /><br />