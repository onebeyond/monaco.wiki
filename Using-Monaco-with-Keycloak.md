# Using Monaco Template with Keycloak 

## Install the Monaco Template

First, we need to install the Monaco Template.

```bash
dotnet new install Monaco.Template
```

![image](https://github.com/onebeyond/monaco/assets/7012958/dfcf057a-2408-4106-8ed1-2db121d31f05)

The following command will show us all the available options within the template:

```bash
dotnet new monaco-backend-solution --help
```

We are going to need these:

![image25](https://github.com/onebeyond/monaco/assets/7012958/b4d8fd9c-fbd9-4504-a122-15af27e8c8ef)

## Create a New Solution

To create a solution named `MonacoWithKeyCloak` that contains the
configuration for Keycloak and a json file with the realm settings, we
will use the following command:

```bash
dotnet new monaco-backend-solution -n MonacoWithKeyCloak -kc -kr monaco-realm
```

![image3](https://github.com/onebeyond/monaco/assets/7012958/c2627ca9-7a09-464f-ab12-35100f2b9bfb)

Now the solution has been created.

These are the files that are different from a vanilla usage of Monaco template

![image4](https://github.com/onebeyond/monaco/assets/7012958/71cda277-9815-46ea-8894-1158b7621c05)

In the solution file we will find a new folder called `KeyCloak` which
contains the json file with the realm configuration:

![image5](https://github.com/onebeyond/monaco/assets/7012958/5ebf56aa-da1e-4b49-bc42-9a181fbdd70a)

The appsettings file in the Api project has endpoints configured to match the name we gave to the realm:

![image6](https://github.com/onebeyond/monaco/assets/7012958/456730b2-59e6-40e0-9fff-789febe2da7a)

And the realm configuration json file itself:

![image7](https://github.com/onebeyond/monaco/assets/7012958/cbbedfc6-7fe0-4cfe-832b-6658b401e8d6)

## Run Keycloak in a Container

For this tutorial we will run Keycloak inside a container. [Here](https://www.keycloak.org/server/containers) you can find very useful information for this purpose.

For now, we will just use Keycloak in development mode:

``` bash
docker run --name monaco-keycloak-tutorial -p 8080:8080 -e
KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=P@ssw0rd
quay.io/keycloak/keycloak:latest start-dev
```

Keycloak is now up and running. We can navigate to <http://localhost:8080> where we will be prompted for the admin credentials we just used in the "docker run" command.

![image8](https://github.com/onebeyond/monaco/assets/7012958/d96e54ec-5012-4620-b8ca-f0473879ed8a)

## Realm Creation

Now it's time to create a new realm by importing the json file provided by the Monaco Template. You will find it in the solution directory.

In the realm selector, click on "Create realm"

![image26](https://github.com/onebeyond/monaco/assets/7012958/4f9ba6b8-4a06-4e6f-b4cb-5bf98e01fe31)

Drag and drop the json file to the "Resource file" area

![imagea](https://github.com/onebeyond/monaco/assets/7012958/8d1d1e2e-a074-4b9d-b5cb-4c07e6f30c31)

Now you can review the json contents and modify the name of the Realm. In this example we'll leave it as is.

![image27](https://github.com/onebeyond/monaco/assets/7012958/1039f715-a6fa-4cca-b858-bffec2f00f18)

The realm is now created, and you can select it in the realms dropdown

![image28](https://github.com/onebeyond/monaco/assets/7012958/b39b7150-dcbf-48eb-a429-40b656a840ae)

## Testing the Realm

At this point, let's see what happens if we try to call an endpoint in our solution.

Open the solution and run the Api project. We will be presented with the Swagger OpenApi user interface.

If we try to execute a call to GET Companies then we receive a 401 status code, since that endpoint requires the caller to
be authenticated and have the `companies:read` scope.

![image29](https://github.com/onebeyond/monaco/assets/7012958/042dbfcb-c073-427a-938b-adbddbbd3637)

![image2a](https://github.com/onebeyond/monaco/assets/7012958/0aced593-5744-4f77-adae-4635eb9ea606)

This means that we need to authorize the caller.

If we click on "Authorize"

![imagef](https://github.com/onebeyond/monaco/assets/7012958/89721885-7536-4207-b4ee-7742c4e53d48)

The following dialog will appear:

![image10](https://github.com/onebeyond/monaco/assets/7012958/44c8967b-d7d3-4802-a096-9c477466eb71)

We leave the default "client id" and select at least the scope that we need for this example, `companies:read`, and click Authorize.

We are now redirected to the Keycloak login page where we are prompted for user credentials.

![image11](https://github.com/onebeyond/monaco/assets/7012958/408513e1-18d0-42e2-96b8-716c443c61e3)

At this point we only have the "admin" user in Keycloak and that is not a valid user for client authentication.

We need to create a new valid user.

## Creating a User

Go to "Users", "Create new user"

![image2b](https://github.com/onebeyond/monaco/assets/7012958/56a262ec-227f-48c3-92ca-1eed9c92e3e0)

Write an email for the user (no need to be real) and switch on "Email verified". Click create.

![image2c](https://github.com/onebeyond/monaco/assets/7012958/bb6ca2a5-69b1-464d-842e-50d5d89c8827)

A message will appear at the top indicating that the user has successfully been created.

![image14](https://github.com/onebeyond/monaco/assets/7012958/4560f104-ca1f-40be-93c8-aa6d8b7e7f29)

Now we need to set a password for the user. Click on the "Credentials" tab and set a password

![image2d](https://github.com/onebeyond/monaco/assets/7012958/d404d360-12b0-4f86-8ebd-6d1aafb2c135)
![image2e](https://github.com/onebeyond/monaco/assets/7012958/f0ee0203-f304-4f5e-9b44-a1c8baf588fc)

![image2f](https://github.com/onebeyond/monaco/assets/7012958/b7b1dc08-3c3f-4b69-adf6-246742ba83ce)

The User is now created and can be authenticated, but we still need to give it the right access permissions.

## Assign a Role to the User

We need to give the User a Role that contains the `companies:read` scope.

Click on Users in the left menu and click on our user `customer1@monaco-realm.com`.

Filter by clients

![image1e](https://github.com/onebeyond/monaco/assets/7012958/3b89d825-049d-4802-9800-41e01226420c)

Filter by "Customer" role and select the role. Click on Assign

![image20](https://github.com/onebeyond/monaco/assets/7012958/4b7ddf3b-b7e6-437c-a97b-e4bbce61f3ae)

Now we can successfully log in through Swagger

![image30](https://github.com/onebeyond/monaco/assets/7012958/7950c6ad-de11-4605-b2b5-a0797f416d8a)

![image22](https://github.com/onebeyond/monaco/assets/7012958/94903c01-df9a-4045-8c00-566594a33e5b)

If we try again calling the GET Companies method, it will no loger
return a 401 or 403.

In this example we have not set a database in the Monaco solution, so it will return a 500 error when trying to connect to the database.

![image31](https://github.com/onebeyond/monaco/assets/7012958/5160d061-3558-4c38-ab4f-574de5f9f5c6)

## Analyse the Access Token

Copy the Access Token from the Authorization Header

![image32](https://github.com/onebeyond/monaco/assets/7012958/234b4faa-601f-4cdd-ab73-108f6e66a10d)

And paste it into a token decoder, like <https://jwt.io/>

![image33](https://github.com/onebeyond/monaco/assets/7012958/4500cdda-70f7-4455-ab82-75405a8f9262)

Let's see some interesting points:

The field Authorized Parties (azp) is set to `monaco-realm-api-swagger-ui` because it is the client_id that we have
used when authorizing in Swagger.

But the field Audience (aud) is set to `monaco-realm-api`, and therefore the **roles** field contains the role `Customer`, and the
**scope** field contains `companies:read` (remember that we assigned the Customer Role of client `monaco-realm-api` to our User).

Why are we getting the scopes and roles from a client different than the one we have set while authorizing?

This is because Keycloak allows the configuration of protocol mappers that can affect how the "aud" is composed. The "Audience Template
Mapper" can be used to add static audiences to both the access token and the ID token. This allows us to explicitly specify the clients that
should be included in the "aud" field.

So, in Keycloak, if we go to the client `monaco-realm-api-swagger-ui`, and to the tab "Client scopes" we will see that it contains by default the client scope `monaco-realm-api`.

![image34](https://github.com/onebeyond/monaco/assets/7012958/0dc2a13e-1e8c-4441-b096-34cd2e811bb5)

Now go to "Client scopes" and select "monaco-realm-api".

Firstly, it is configured to be added as a "scope" in the token

![image35](https://github.com/onebeyond/monaco/assets/7012958/a752cdf4-fe4e-4dc9-b060-33e9aa8dfcfc)

Secondly, in Mappers tab, it contains a mapper of type "Audience"

![image36](https://github.com/onebeyond/monaco/assets/7012958/3169416e-c22d-4174-b252-47effd0739f3)

Which finally is configured to include the client `monaco-realm-api` in the "aud" field of the access token

![image37](https://github.com/onebeyond/monaco/assets/7012958/d9e546a2-abfa-455e-9471-9652f1bb12d0)

So, in summary, this feature allows us to share the configuration of one client within other clients, which avoids the need for duplication.
