## Building process 
To build the application you have to set jetty:run-war as goal in run configurations.  
Then you have to type http://localhost:8080/ in your browser window.

## Description of the application interface 
This is the the view that you are going to see, when the application is started. Tables with groups and students are filled automatically from sql-script.
![]( https://github.com/FlySooHigh/CRUDTestTaskVaadin/blob/master/images/GitVaadinInterface1.JPG)
Update and delete buttons are hidden, but they are going to appear, when you will make a selection in a grid.  Also, the number of the group that you selected will be automatically inserted into student filter, so that you can see all the students in the given group.
![]( https://github.com/FlySooHigh/CRUDTestTaskVaadin/blob/master/images/GitVaadinInterface2.JPG)
When you select any student from the student table, update and delete buttons for students appear as well.
![]( https://github.com/FlySooHigh/CRUDTestTaskVaadin/blob/master/images/GitVaadinInterface3.JPG)
If you push update or create button, then you will see new modal window, which will allow you to modify information in the selected row.
![](https://github.com/FlySooHigh/CRUDTestTaskVaadin/blob/master/images/GitVaadinInterface4.JPG)