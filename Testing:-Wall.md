## Wall Tests
Wall - 01 | Wall - Create Post <br />
Wall - 02 | Wall - Delete Post <br />
Wall - 03 | Wall - View Post <br />
Wall - 04 | Wall - View Post - Comment <br />
Wall - 05 | Wall - View Post - Delete Comment <br />
Wall - 06 | Wall - Like <br />
Wall - 07 | Wall - Comments <br />
Wall - 08 | Wall - Comments - Delete <br />

<br />
<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Wall - 01</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Wall - Create Post</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>User creates a post on the feed.</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Wall </li>
                <li>Write a post in the post form under the Wall navbar</li>
                <li>Click the post button</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>User will see the post under the post form after submitting </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>If post was empty it will not submit, posts must be atleast 1 character long. </td>
    </tr>
</table>
<br /><br />

<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Wall - 02</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Wall - Delete Post</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>User deletes a post.</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, User was the post creator</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Wall </li>
                <li>Write a post in the post form under the navbar</li>
                <li>Click the delete button</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>User will no longer see the post in the feed</td>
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
        <th ALIGN=LEFT>Wall - 03</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Wall - View Post</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>User views a single post on the Wall.</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Wall has at least 1 post</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Wall </li>
                <li>Click the view button on the post</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>User is redirected to the selected post </td>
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
        <th ALIGN=LEFT>Wall - 04</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Wall - View Post - Comment</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>User makes a comment on the post in the post wall </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Wall has at least 1 post</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Wall </li>
                <li>Click the view button on the post</li>
                <li>In the form at the bottom of the post wall write a comment</li>
                <li>Click the post button</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>Comment will appear just above the comment form</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>Comment was empty</td>
    </tr>
</table>
<br /><br />

<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Wall - 05</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Wall - View Post - Delete Comment</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>User deletes a comment on the post in the post wall</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Wall has at least 1 post, User has commented on at least one existing post
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Wall </li>
                <li>Click the view button on the post</li>
                <li>Click the delete button on a comment that you had made on the post</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>Page will refresh and comment will be gone</td>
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
        <th ALIGN=LEFT>Wall - 06</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Wall - Like</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>User likes a post on the Wall </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Wall has at least 1 post</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Wall </li>
                <li>Click the like button on the post</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>If the user had not previously liked the post it will increment by 1, otherwise it will decrease the total
            counter by 1</td>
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
        <th ALIGN=LEFT>Wall - 07</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Wall - Comments</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Dropdown showing the comments on the post</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in, Wall has at least 1 post with at least 1 comment</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Wall </li>
                <li>Click the comments button on a post</li>
                <li>If more than 3 comments: Click see more button to see the rest of the comments</li>
                <li>Can make a comment in the form in you choose. Click Submit when you are done</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>The user will see the comments when they click the comments button on the post. If the user clicks the see
            more button they will see all of the comments. If the user makes a comment they will be redirected to the
            post  when they click submit</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>If the comment is empty the system will raise an error</td>
    </tr>
</table>
<br /><br />

<table>
    <tr>
        <th ALIGN=RIGHT>Test Case ID:</th>
        <th ALIGN=LEFT>Wall - 08</th>
    </tr>
    <tr>
        <th ALIGN=RIGHT>Test Case Name:</th>
        <th ALIGN=LEFT>Wall - Comments - Delete</th>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Description:</td>
        <td>Delete a comment to a post</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Pre-Conditions:</td>
        <td>User is logged in,Wall has at least 1 post with at least 1 comment that the user made</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Normal Flow:</td>
        <td>
            <ol>
                <li>Navigate to the Wall </li>
                <li>Click the comments button on a post</li>
                <li>Find the comment that you made and click the delete button on it</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Alternative Flow:</td>
        <td>None</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>If Success:</td>
        <td>The page will reload and the comment will no longer be there</td>
    </tr>
    <tr>
        <td ALIGN=RIGHT>Possible Errors:</td>
        <td>None</td>
    </tr>
</table>
<br /><br />