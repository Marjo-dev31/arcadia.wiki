This application use Angular 17 and API Express.JS (for know prerequisites go to README.md).

# The route of an HTTP request:
* In front-end: 

![image](https://github.com/user-attachments/assets/42b6767f-c45b-4241-9f4d-c73eb3139147)


* In back-end:

![image](https://github.com/user-attachments/assets/85b8d7b3-8189-4284-9d75-4d279d5807ef)


Note:
- Controllers communicate with query folders and query access to MySQL or MongoDb database.
- Controllers use response class to initiate a new response

# Interceptors, middlewares and guards

There are some interceptors and middlewares to manage the HTTP request.
There are 2 interceptors: the auth.interceptor to add the token (if exists) to the header of the request and the error.interceptor to redirect to error page if there is an error in the request.
And there are 4 middlewares: the auth.js take the token in the header of the request and check its validity, the verifyroles.js checks if the role is includes in the allowed roles, the fileupload.js download the file in the folder upload, and send-mail.js send an email to the new user when the administrator create an account.    

Finally, 2 guards exist to allows you to access back-office: the auth.guard to check if a token exists (if not, redirect to connection page) and the role.guard to check if the role have the right to see the section (if not a mention tell you 'Vous n'avez pas accès  à cette section')