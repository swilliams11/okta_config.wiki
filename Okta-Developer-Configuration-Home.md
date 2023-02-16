# Okta Developer Setup
This Wiki describes how to setup and configure the Okta developer instance and generate sample JWTs.

## Register
1. https://developer.okta.com/signup/
This will allow you to generate your own Okta developer instance that looks like this. 
`YOUR_CUSTOM_ID.oktapreview.com`
2. Next, you login to your Okta instance using the username and password that you created when you registered.

## Configure Okta Application
1. On the left of the screen click applications. 
![image](https://user-images.githubusercontent.com/5075006/219454005-7e0d0218-6b64-4db4-9585-02e8bb300b80.png)

2. Click Create App Integration
![image](https://user-images.githubusercontent.com/5075006/219459180-d7017902-278c-45a9-a28f-40b9d1569cf8.png)

3. Select OIDC then select Web.
![image](https://user-images.githubusercontent.com/5075006/219460415-cce57fdf-1bf9-4f30-9b44-88a82fb9a69b.png)

4. Select the options as shown below. You will need to come back to this application and edit it with URIs from Apigee.
**Do not select Federation Broker mode.**
![image](https://user-images.githubusercontent.com/5075006/219469663-9b4a58cc-4a03-4c26-aac8-9b435a09cf0a.png)


## Configure Okta Users
1. From the left side of your screen select Directory > People, then click Add a Person.

![image](https://user-images.githubusercontent.com/5075006/219470446-e3e8fc64-1c02-4743-8129-b4502e17e88f.png)

2. Complete the information for a new person and save it.

![image](https://user-images.githubusercontent.com/5075006/219470639-ed911e7b-5cad-4bba-ab2f-ebe2bcf1b2e4.png)

3. Then select the person you just created.

![image](https://user-images.githubusercontent.com/5075006/219471922-57024f96-a105-4a33-94e1-d2da84fcaaa7.png)

4. Assign the user to the Application that you created earlier.  

![image](https://user-images.githubusercontent.com/5075006/219472126-624139e2-2960-4b74-97c4-c26a3b777242.png)

5. Now you should see the assigned application to the user you just created.

![image](https://user-images.githubusercontent.com/5075006/219473177-e6aa7695-e40d-43db-af07-5126933cfd98.png)

**NOTE**: As an alternative, you could create a group and assign the user to the Group and then assign that Group to the Application you created earlier. 



