# Handle registration with nickServ

NickServ can be found under the 'help' tab of the client and allows you to make an account and register your handles. Registering a handle gives you exclusive rights to the handle and allows you to register memos.

To get a full list of nickServ's commands, message ``help`` to nickServ.

![nickyserv](https://user-images.githubusercontent.com/69427753/187281889-00138147-6546-45ad-a4ba-65556725fe53.png)

## Registering a handle

To register a handle, message ``register [password] [email]`` to nickServ, with a password and your email instead of [password] and [email]. This will create an account and register your handle to it. You can also type ``help register`` for more information.

![reggy](https://user-images.githubusercontent.com/69427753/187274845-e468df7c-5bfc-4e98-9714-100e2cf00673.png)

![helpregi](https://user-images.githubusercontent.com/69427753/187274976-af01aae2-b074-41cb-a46c-42b90c1b74e9.png)

The email is only used for resetting your password, it's fine to put in a fake one, but you probably won't be able to recover your account if you lose your password.

## Signing in

To log into your account in the future, message `identify [password]` to nickServ:

![login](https://user-images.githubusercontent.com/69427753/187276306-444d4a62-7b2b-4901-8ca3-ce84499971c9.png)

You can also set Pesterchum to sign into your account automatically in options:

![auto identify](https://user-images.githubusercontent.com/69427753/187276815-0a366d96-80be-4579-afed-0d771cb9b708.png)

## Protecting your handle

To require people to identify before being able to use your handle, message `set kill on` to nickServ. When kill is turned on, anyone who doesn't message ``identify [password]`` to nickServ when getting on the handle will be kicked after a minute.

![2022-08-29_20-58](https://user-images.githubusercontent.com/69427753/187277235-4d309bd3-8e4e-4c8b-9dfe-15454e1a985f.png)

Alternatively, you can message ``recover [handle] [password]`` to nickServ to manually kick someone off of your registered handle.

![recover](https://user-images.githubusercontent.com/69427753/187277806-b9c4076a-450e-42bc-9b10-6762f852012f.png)

## Expiry
By default, handle registrations expire if you don't sign in for 90 days. 

![2022-08-29_21-09](https://user-images.githubusercontent.com/69427753/187279102-c1d88f6e-07a1-4b1d-8c80-b5a566149b76.png)

You can check a handle's expiry date by messaging `info [handle]` to nickServ. Mods can set a handle to never expire at request.