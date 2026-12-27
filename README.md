# Identity Lifecycle Automation with Microsoft Entra ID

A lab project that automates what happens to an employee's account when they join, change department or leave. HR fills in a form, and Power Automate updates Microsoft Entra ID.

Built by Divine Oguamanam.

> This is a simulation. AeroMedia Global and its employees are made up, and everything runs in a test tenant.

## The problem

When IT manages accounts by hand:

- new employees wait for access
- people who change department keep access they no longer need
- accounts of former employees stay active

This project handles the three stages, called Joiner, Mover and Leaver, with three automated flows.

## How it works

```mermaid
flowchart LR
    F[HR form, Microsoft Forms] --> P[Power Automate flow]
    P --> E[Account in Microsoft Entra ID]
    P --> G[Microsoft 365 groups]
```

| Stage | HR fills in | The flow does |
|---|---|---|
| Joiner | Name, email, department, start date | Creates the account |
| Mover | Employee email, new job title, new department | Updates the profile, removes the old group and adds the new one |
| Leaver | Employee email | Disables the account and removes it from its department group |

## Tools

| Tool | Used for |
|---|---|
| Microsoft Entra ID | User accounts |
| Microsoft Forms | The three HR forms |
| Power Automate | The three flows |
| Microsoft 365 Groups | Department access |
| Azure portal and Entra admin center | Checking the results |

## 1. Joiner: create an account

The **HR Onboarding Intake Portal** asks for the new employee's name, corporate email, department and start date.

![Onboarding form](Images/step%208.jpg)

The flow has three steps:

1. **When a new response is submitted** starts the flow.
2. **Get response details** reads the answers.
3. **Create user** creates the account in Entra ID with a temporary password.

![Joiner flow](Images/step%2020.jpg)

**Test:** I submitted the form for a new engineer, Simon Jackson. The flow succeeded, and the account appeared in Entra ID.

![Successful Joiner run](Images/step%2026.jpg)

![New account in Entra ID](Images/step%2028.jpg)

## 2. Mover: change department

The **HR Internal Transfer & Promotion Portal** asks for the employee's email, new job title and new department.

![Transfer form](Images/step%2029.jpg)

### What went wrong first

My first version only updated the profile. I tested it with Myria Sanchez, who moved from Marketing to Operations, but she stayed in the Marketing group. Changing the department field does not change membership of a group whose members are assigned by hand.

![Myria is still in the Marketing group](Images/step%2041.jpg)

I added two steps to the flow: **Remove member from group** and **Add member to group**.

![Step that removes the old group](Images/step%2043.jpg)

The Operations group did not appear in the Microsoft Teams list, because it had no team yet. I first entered the group's Object ID by hand, then used the Office 365 Groups connector in the final flow.

### Final test

I moved Sarah Lee from Marketing to Operations. All five steps succeeded.

![Successful Mover run](Images/step%2048.jpg)

She was removed from the Marketing group and added to the Operations group.

![Marketing group after the move](Images/step%2049.jpg)

![Operations group after the move](Images/step%2050.jpg)

## 3. Leaver: close access

The **HR Employee Offboarding Portal** asks only for the employee's email.

![Offboarding form](Images/step%2052.jpg)

The flow sets **Account Enabled** to **No**, then removes the person from the Marketing group.

![Step that disables the account](Images/step%2060.jpg)

**Test:** I submitted the form for Justin Blakeley. The flow succeeded, his account was disabled and he was no longer in the Marketing group.

![Successful Leaver run](Images/step%2064.jpg)

![Disabled account](Images/step%2065.jpg)

![Marketing group after offboarding](Images/step%2066.jpg)

## Results

| Test | Result |
|---|---|
| A form creates a new account | Passed |
| A transfer removes the old group and adds the new one | Passed |
| Offboarding disables the account | Passed |
| Offboarding removes the person from the Marketing group | Passed |

## Security ideas used

- **Least privilege:** a transfer removes the old access as well as adding the new.
- **Fast offboarding:** one form disables the account and removes the department group.
- **Separate flows:** a transfer can never create an account by accident.
- **Run history:** Power Automate records every run, so each change can be checked.

## Limits

- Every new account gets the same temporary password. A real company should create a random one for each person.
- The Joiner flow does not add new employees to a group yet.
- The start date is collected but not used.
- The Mover and Leaver flows use fixed groups, so they work only for the departments in this lab.
- Offboarding removes one group, not all of them, and does not end sessions that are already open.
- Nobody has to approve a request before a flow runs.

## Next steps

- Dynamic groups based on the department
- Random temporary passwords
- Ending open sessions during offboarding
- An approval step
- Multi-factor authentication and Conditional Access
- A connection to a real HR system

## What I learned

- A user's profile and their group memberships are separate. Updating one does not update the other.
- Testing with a real transfer showed a problem that a successful run had hidden.
- Removing old access matters as much as giving new access.

All 66 screenshots of the build are in the [`Images`](Images) folder.

## Contact

- LinkedIn: [divine-oguamanam](https://linkedin.com/in/divine-oguamanam-a21765337)
- X: [@syskko](https://twitter.com/syskko)
