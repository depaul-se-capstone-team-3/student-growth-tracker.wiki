# Handsontable Tutorial

## What is it?
“Handsontable is a JavaScript component for creating Excel-like spreadsheets in modern web apps. Its virtual rendering engine allows you to play with large amounts of data without worrying about performance issues.” 
– Handsontable.com

## Basic Installation:

### Downloading via bower package manager
It seems like a good idea to download the bower package manager because it is simple to install, as well as then installing both **JQuery** and **Handsontable**. **Bower** also manages the dependencies for **Handsontable** which we would have to do on our own without it. 
Before we can do anything with **Bower**, we need three other pieces of software installed on our computers. They are:
* git
* node
* npm

**node** and **npm** are both necessary to work with **javascript**, and can be downloaded together from **node.js.org.** The installation does not take very long, and everything should be downloaded to the correct locations. 

To download **Bower** simply type the following into a command prompt window (after having downloaded the package from node.js.org):

    $npm install –g bower

(I had to add **sudo** at the beginning so that I was the root user.)

Once you have installed **Bower**, Installing **Handsontable** is as simple as typing:
	 $bower install handsontable --save
The command prompt will ask you something about sending reports from your computer to update the company on how **Handsontable** is working, just type y or n. 

###This next piece is from the **Handsontable** webpage:

Bower manages all dependencies so you can just sit back and wait. After **Handsontable** is downloaded, embed the code to your project – you will find all the files in the **/dist** directory, therefore your code probably looks like:

    <script src="/dist/handsontable.full.js"></script>
    <link rel="stylesheet" media="screen" href="/dist/handsontable.full.css">

##Using HandsOnTable in web2py:
Here is a quick example of how to incorporate **Handsontable** within a **web2py** project. The following link goes through a simple tutorial on how to add **Handsontable** to a **web2py** project:

http://www.pyguy.com/web2py/web2py-handsontable-tutorial-1-populating-a-handsontable-grid-using-web2py/

While I would not assume this is reliable for any reason, it is a good starting point for seeing how to interact **web2py** with handsontable. 


##Example
    <div id="grade_table">
    </div>
    <script type="text/javascript">
        gradeTableData = {{=XML(grid.json())}},
        container = document.getElementById('grade_table'),
        gradeTable = new Handsontable(container,{
            data: gradeTableData, 
            colHeaders:[
                "assignment Name",
                "Date Assigned",
                "Due Date",
                "Grade Type",
                "Total Score",
                "Pass/Fail?"
            ],
            columns: [
                {data: 'name'},
                {data: 'date_assigned'},
                {data: 'due_date'},
                {data: 'grade_type'},
                {data: 'score'},
                {data: 'isPassFail'}
        ],
            minSpareRows: 0,
            rowHeaders: false,
            colWidths:[125,105,105,105,105,105,105],
            manualColumnResize: true,
            contextMenu:true});
    </script>

The div is necessary so that there is a container to place the table in. The big feature here is the second parameter when creating a new Handsontable. This is where we pass all the formatting parameters to make the table show and look the way we want it to. 

###BIG NOTE

An issue I ran into was that the javascript could not understand what a **var** was when trying to render the table, so it constantly was crashing. All the examples of using Handsontable within html show the use of **var** before a variable definition. Once I opened the javascript console in google chrome, it alerted me to the fact that it could not define **var**. I removed **var** from all the variables, and it started running correctly.


For more information on how to format **Handsontable** check this link for the documentation:

http://www.Docs.handsontable.com




