Welcome to the Decoupled-Django-and-React wiki!
This project intended to create a Django web app with a javascript frontend using React.

http://localhost:8000/api/users/:
![image](https://user-images.githubusercontent.com/81876912/223446322-a2555101-ae4e-428e-905c-5facb7b50f27.png)

Home:
![image](https://user-images.githubusercontent.com/81876912/223444199-c3efd8d1-a486-42b5-b18f-c9cf1e0bb684.png)

Articles:
![image](https://user-images.githubusercontent.com/81876912/223445097-38dd3dcc-9b43-4958-9dcd-8832816de414.png)

![image](https://user-images.githubusercontent.com/81876912/223444606-5e35c35f-6e1c-4c9d-ba6a-459976577821.png)

Edit and delete articles:
![image](https://user-images.githubusercontent.com/81876912/223445454-d2866d45-a14a-4524-9c60-1dcaa8828ba7.png)

![image](https://user-images.githubusercontent.com/81876912/223444780-6b48ffbc-6193-4e9a-9e3f-9dc8f0ba56d1.png)

Project Set Up Ipsum & Dolor on Windows 11

1. make sure you have javascript, python and pip installed
2. install django and django rest framework and react-router-dom

python -m pip install Django
pip install djangorestframework
npm install react-router-dom@6
python -m pip install django-cors-headers

3. cd into directory Project_Ipsum_and_dolor/APIProject and start the server

python manage.py runserver

4. cd into directory Project_Ipsum_and_dolor/mysite_react in a new terminal and start the server
npm run dev

5. go to http://localhost:5173/ to the frontend
6. got to http://localhost:8000/api/articles/ to see the django rest api


optional: create user account

7. cd into directory Project_Ipsum_and_dolor/APIProject in a new terminal and run the following command
python manage.py createsuperuser

8. follow the instructions to make your own user account

9. got to http://localhost:8000/admin and log yourself in

