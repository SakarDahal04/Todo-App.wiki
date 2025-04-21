Welcome to the Todo-App wiki!

# The cycle that happens during the update functionality:

1. The user clicks the edit button:
    This triggers teh JS code that is inside of list.html file
    It shows the modal which is initially empty
    Then it makes the AJAX fetch request to /update_task?id=${taskId}

2. The request is received by Django
    The Id is extracted and the form is made with the data prefilled.
    This is sent back to update_task.html file which contains just the form fields
    This form fields will contain the required content which was stored in the database as:
```
    <div>
        <label for="id_title">Title:</label>
        <input type="text" name="title" value="django docs learning" class="form-control" placeholder="Add new task..." required id="id_title">
    </div>

    <div>
        <label for="id_status">Status:</label>
        <input type="checkbox" name="status" class="form-check-input" id="id_status" checked>
    </div>
```

    This is stored in the form in the dictionary and sent back to the update_task.html file

3. Inside of update_task.html file, we can extract those elements like:
        form.title  --> django docs learning
        status      --> checked
    on the basis of the instances

    On the basis of these, the form is created. The HTML file will then look like:

```
    <input type="hidden" name="csrfmiddlewaretoken" value="FN32zRglW6tekq0IivM0aXcU1ixh2lVrkjY4WbtPJb5ORtfhyDzRjoifwnvusng9">
    <div class="mb-3">
    <label for="id_title" class="form-label" style="width:100%; color: red;">Title:</label>
    <input type="text" name="title" value="django docs learning" class="form-control" placeholder="Add new task..." required id="id_title">
    </div>
    <div class="mb-3 form-check">
    <input type="checkbox" name="status" class="form-check-input" id="id_status">
    <label for="id_status" class="form-check-label">Completed</label>
    </div>
    <input type="hidden" name="task_id" value="8">
    <button type="submit" class="btn btn-primary">Update</button>
```

4. The HTML file i.e update_task.html will be sent back to the fetch request which is then extracted in the text format as
```
return response.text()
```


5. The obtained html will be passed inside the <form> element inside of the modal by targetting the element:
```
document.getElementById("edit-task-form").innerHTML = html;
```

6. When the user edits and submits the form, it will then make the POST request to the update_task function.
    This updates the task in the database.
    Then the flow is redirected back to the main page.

# The cycle that happens during the delete functionality:

1. When the button is clicked the taskID and taskTitle is collected.
    Then we set the task title for the modal

2. Access the form element that have the functionality for deleting which is defined inside of the modal. 
    Here we don't need the separate file as we don't have to edit anything

3. Set the action for the form submission:
```
deleteForm.action = `/delete_task/${taskId}/`;
```

4. This will setup the modal. Then show up the modal by accessing the modal by the id.

5. When the delete button is pressed inside of the modal, request get sent to views.py as the POST request. 
    This will look up the content in the database and delete the task from the database.
    Then it redirect back to the homepage.