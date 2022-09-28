# Context Flow Diagram

![diagram3](https://user-images.githubusercontent.com/13296034/192838761-1149c48a-3a64-4886-874a-67e586f25782.png)

# Personas, Epics, and Selected Stories
##  Personas
### Parent (or Guardian)

This persona consists of parents and guardians of middle-school aged students who are looking to make a decision on what high schools their kids should apply to. They can use Shortlist to:

1. View personalized recommendations of High Schools (based on their own prior choices)
2. Categorize recommended High Schools as "rejected," "shortlist1," "shortlist2," "shortlist3"
3. Forum with other parents
4. Account registration & management
5. Recommend Chosen Schools to Students

### Student

A student is a user that is actively looking for a High School to apply for. Students are able to use Shortlist to:

1. View personalized recommendations of High Schools (based on their own prior choices)
2. Categorize recommended High Schools as "rejected," "shortlist1," "shortlist2," "shortlist3"
3. Share lists with his parent
4. Chat with other students


### Shortlist Support

A shortlist support analyst (Human Support) is responsible for monitoring the system, verifying the user identfication, checking end-user's help requests, maintaining application policies, and communicating with the superiors to make application run smoothly.

1. Administer the Website as a "Superuser"
2. User Authentication
3. Customer support  

## Epics

### **(Parent & Student)** View personalized recommendations of High Schools

![epic-activity-diagam](https://user-images.githubusercontent.com/13296034/192873807-2189cb15-dc6e-4a76-804a-3d8cb467d068.png)

<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td><a href="https://github.com/gcivil-nyu-org/team-2-inperson/issues/4">#4</a></td><td> As a student/parent,</td><td>I want Shortlist to</td><td><b>
    select candidate High Schools for me</b></td><td>
    so that I always have choices, whether I know what to search for or not</td>
    </tr>
    <tr><td><a href="https://github.com/gcivil-nyu-org/team-2-inperson/issues/12">#12</a></td><td> As a student/parent,</td><td>I want Shortlist to</td><td><b>
    let me choose a subset of High School features/dimensions</b></td><td>
    so that my simplified view shows me what I'm interested in</td>
    </tr>
    <tr><td><a href="https://github.com/gcivil-nyu-org/team-2-inperson/issues/11">#11</a></td><td> As a student/parent,</td><td>I want Shortlist to</td><td><b>
    provide a simple view of each High School</b></td><td>
    so I can make quick judgements</td>
    </tr>
    <tr><td><a href="https://github.com/gcivil-nyu-org/team-2-inperson/issues/13">#13</a></td><td> As a student/parent,</td><td>I want Shortlist to</td><td><b>
    provide a detailed view of each High School</b></td><td>
    so that I can break ties more easily</td>
    </tr>
</table>

### **(Parent & Student)** Categorize recommended High Schools as "rejected," "shortlist1," "shortlist2," "shortlist3"

<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td><a href="https://github.com/gcivil-nyu-org/team-2-inperson/issues/5">#5</a></td><td> As a student/parent,</td><td>I want Shortlist to</td><td><b>
    let me categorize candidate High Schools into lists</b></td><td>
    so that I can better organize the schools that I'm interested in</td>
    </tr><tr><td><a href="https://github.com/gcivil-nyu-org/team-2-inperson/issues/6">#6</a></td><td> As a student/parent,</td><td>I want Shortlist to</td><td><b>
    let me manage the name/icons/colors of these lists</b></td><td>
    so that I can visually identify which list is for which purpose</td>
</table>

### **(Parents)** Account Registration and Management

<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td>1</td><td> As a parent,</td><td>I want Shortlist to</td><td><b>
    let me create an account by providing an email and password</b></td><td>
    </tr>
    <tr><td>2</td><td> As a parent,</td><td>I want Shortlist to</td><td><b>
    let me log into my account with my email address and password</b></td><td>
    </tr>
    <tr><td>3</td><td> As a parent,</td><td>I want Shortlist to</td><td><b>
    let me recover my account using the email address I provided</b></td><td>
    </tr>
    <tr><td>4</td><td> As a parent,</td><td>I want Shortlist to</td><td><b>
    let me modify my account profile</b></td><td>
    I can use personal nickname and profile photo to show my personality</td>
    </tr>
    <tr><td>5</td><td> As a parent,</td><td>I want Shortlist to</td><td><b>
    keep track of my school quality priorities</b></td><td>
    Shortlist will be able to pick the best fit school according to my selection</td>
    </tr>
    <tr><td>6</td><td> As a parent,</td><td>I want Shortlist to</td><td><b>
    let me verify my guardian status for my account</b></td><td>
    I will gain my access to app feature that is not available for minors like the discussion forum</td>
</table>

### **(Parents)** Forum to Chat with Other Parents

<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td>1</td><td> As a parent,</td><td>I want Shortlist to</td><td><b>
    Let me join the forum together with other parents</b></td><td>
    I could share and obtain valuable information about different high schools</td>
</table>

### **(Parents)** Recommend Chosen Schools to Students

<table>
    <tr><td></td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td><a href="https://github.com/gcivil-nyu-org/team-2-inperson/issues/52">#52</a></td><td> As a Parent,</td><td>I want Shortlist to</td><td><b>
    share my preferred schools to my parent/child</b></td><td>
    my selections will appear among their school recommendations so we have a better chance of a "match"</td>
</table>


### **(Students)** Share Shortlist with Parents

<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td><a href="https://github.com/gcivil-nyu-org/team-2-inperson/issues/19">#19</a></td><td> As a student,</td><td>I want Shortlist to</td><td><b>
    Share my chosen lists with parents</b></td><td>
    my parents and I are on the same page with what I want from a high school</td>
</table>

### **(Students)** Chat with Other Students

<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td>1</td><td> As a student,</td><td>I want Shortlist to</td><td><b>
    Allow me to chat with other students who are interested in the same schools</b></td><td>
    I can connect with my peers</td>
</table>

### **(Shortlist Support)** User Authentication
<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td>1</td><td> As an admin,</td><td>I want to authenticate/verify</td><td><b>the user's identity provided by the system from the user</b></td><td>
    so that website networks keep secure and only authenticated users or processes gain access to their protected resources.</td></tr>
 </table>

### **(Shortlist Support)** Customer Support
<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td>1</td><td> As an admin,</td><td>I want to help</td><td><b>the end-user to understand how to use the application or feature</b></td><td>
    so that users can experience the application features.</td></tr>
    <tr><td>2</td><td> As an admin,</td><td>I want to respond/help</td><td><b>the end-user with reported problems/issues/feedback</b></td><td>
    so that users can continue to experience the application features smoothly and maintain the terms & privacy policy.</td></tr>
    <tr><td>3</td><td> As an admin,</td><td>I want to identify</td><td><b>potential solutions if system experience the problem</b></td><td>
    so that the operational processes in an application run smoothly for the users.</td></tr>
    <tr><td>4</td><td> As an admin,</td><td>I want to communicate</td><td><b>with the senior staff/superiors/senior engineers via system report which includes benefits, shortcomings, unresolved user issues or any encountered problems with the application</b></td><td>
    so that they can make better decisions and improvements.</td></tr>
</table>

### **(Shortlist Support)** Administer the Website as a "Superuser"
<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td>1</td><td> As an admin,</td><td>I want to manage</td><td><b>the user's profiles by taking appropriate action on suspicious profiles</b> 
    </td><td>
    so that eligible users only can have the profile and maintain the customer terms.</td></tr>
    <tr><td>2</td><td> As an admin,</td><td>I want to monitor</td><td><b>suspicious user activities (offensive posts/chats/contents) by following the website's terms & privacy policy</b></td><td>
    so that able to maintain the terms of use and prevent internet harassment/cyberbullying</td></tr>
    
</table>

### (System) Data management / Algorithm
<table>
    <tr><td>ID</td><td>Persona</td><td colspan="2" align="center">Need</td><td>So...</td></tr>
    <tr><td>5</td><td> As a student/parent,</td><td>I want Shortlist to</td><td><b>
    combine data from multiple sources</b></td><td>
    so that I don't have to search in multiple places</td>
    </tr>
    <tr><td>6</td><td> As a student/parent,</td><td>I want Shortlist to</td><td><b>
    "learn" from my choices</b></td><td>
    so I know that Shortlist and I are on the same page</td>
    </tr>
</table>