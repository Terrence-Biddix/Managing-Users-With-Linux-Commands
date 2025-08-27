# Managing-Users-With-Linux-Commands

## Objective

The purpose of this lab was to practice managing user accounts and permissions in a Linux environment. This included adding new users, modifying group memberships, assigning file ownership, and deleting users—all of which are essential skills for system administration and security management.

### Skills Learned

- Adding and managing users in Linux using the useradd, usermod, and userdel commands

- Assigning primary and secondary group memberships

- Managing file ownership with chown

- Understanding authentication and authorization in Linux environments

- Applying sudo for administrative privileges

### Tools Used

- Linux Bash shell

- useradd, usermod, userdel, and chown commands

- sudo for superuser privileges

## Steps
##### Task 1: Add a new user

A new employee, researcher9, joined the organization. To add them to the system use: sudo useradd researcher9
sudo usermod -g research_team researcher9

*Ref 1: Adding researcher9 and assigning them to the research_team group*

<img width="796" height="149" alt="ML 1" src="https://github.com/user-attachments/assets/6d49e420-c1ed-40df-9674-b0c67be611f0" />


##### Task 2: Assign file ownership

The employee was assigned ownership of project_r.txt. Ownership was changed using:

sudo chown researcher9 /home/researcher2/projects/project_r.txt


*Ref 2: researcher9 now owns the project_r.txt file*

<img width="932" height="131" alt="ML 2" src="https://github.com/user-attachments/assets/2dfd8922-2e75-419a-9240-468c5473c091" />


##### Task 3: Add the user to a secondary group

Later, the employee also joined the sales_team group while keeping research_team as the primary group:

sudo usermod -a -G sales_team researcher9


*Ref 3: researcher9 added to sales_team as a secondary group*

<img width="730" height="97" alt="ML 3" src="https://github.com/user-attachments/assets/0620b83f-86e2-4f25-8e00-1536681d4111" />



##### Task 4: Delete a user

When the employee left the organization, their account was removed:

sudo userdel researcher9
sudo groupdel researcher9


*Ref 4: researcher9 and their group deleted from the system*

<img width="930" height="104" alt="ML 4" src="https://github.com/user-attachments/assets/c76b52a0-c646-4dec-aa55-c7d58c664677" />
<img width="576" height="54" alt="ML 5" src="https://github.com/user-attachments/assets/4535c51e-8293-4b60-9b85-2124633d302e" />



## Conclusion

This lab demonstrated how to effectively manage user accounts in Linux, including:

- Adding new users to the system

- Assigning users to groups

- Changing file ownership

- Deleting users and associated groups

These skills are foundational for system administrators and security professionals to maintain proper access control and ensure secure system operations.
