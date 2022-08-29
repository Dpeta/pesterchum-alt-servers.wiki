# Memo management with chanServ
ChanServ can be found under the 'help' tab of the client and allows you register and moderate memos/channels. Registering a memo lets you keep OP ![](https://pesterchum.online/img/op.png) after leaving the memo and allows you to actually moderate your memo and ban users.

![chanservvv](https://user-images.githubusercontent.com/69427753/187296632-e5a85048-7b8c-47c8-9733-e501ccb58246.png)

To register memos, you need to have [registered with nickServ](https://github.com/Dpeta/pesterchum-alt-servers/wiki/Handle-registration-and-ownership) and be [logged in](https://github.com/Dpeta/pesterchum-alt-servers/wiki/Handle-registration-and-ownership#signing-in).

To get a full list of chanServ's commands, message `help` to chanServ after signing in.

## Registration
To register a memo, you first need to be an OP ![](https://pesterchum.online/img/op.png) in an unregistered memo, then message `register #memo` to chanServ.

![memo1](https://user-images.githubusercontent.com/69427753/187285596-f649a505-98f6-4116-b6f2-96595ead22af.png)

![memo2](https://user-images.githubusercontent.com/69427753/187285607-8d368b59-ce29-4f2b-b99b-00fadefa78fa.png)

For more info, message `help register` to chanServ.

![help](https://user-images.githubusercontent.com/69427753/187286125-3630874d-44d3-4631-8525-95e5abd6fca0.png)

(The /msg command isn't available on Pesterchum, you have to directly message the bot instead.)

## Protection
Memo owners are by default protected ![](https://pesterchum.online/img/admin.png), which means they cannot be kicked by normal OPs. To temporarily grant protection to someone else, message ``protect [#memo] [user]`` to chanServ.

![2022-08-29_22-14](https://user-images.githubusercontent.com/69427753/187290141-e869aa1b-9c78-47c3-a1f3-83258849b706.png)

![2022-08-29_22-14_1](https://user-images.githubusercontent.com/69427753/187290151-b80e4b52-d94a-422d-9f16-00fcd4044645.png)

## Entry messages
To set an entry message, message ``entrymsg [#memo] add [message]`` to chanServ.

![2022-08-29_21-54_1](https://user-images.githubusercontent.com/69427753/187286784-bdaaf2f7-f0aa-4f84-8922-11a9f7064b07.png)

![2022-08-29_21-54_2](https://user-images.githubusercontent.com/69427753/187286899-8b13eb6c-b96e-4b35-9018-0152f54824ff.png)

## Persistence
To make chanServ stay in a memo and always keep the memo open, message ``set persist [#memo] on`` to chanServ.

![2022-08-29_21-57](https://user-images.githubusercontent.com/69427753/187287119-27e07a88-8ef8-4017-89f5-a0e06437b227.png)

![2022-08-29_21-57_1](https://user-images.githubusercontent.com/69427753/187287197-3636bd5b-afd0-4529-8d3e-e5db4fcccaa9.png)

## Permanently banning users
To permanently ban a user from your memo, message ``ban [#memo] [user] [reason]`` to chanServ. This will ban the user by IP address.

![2022-08-29_22-22](https://user-images.githubusercontent.com/69427753/187291455-3657bdf0-240e-4333-af03-fef8ec605d09.png)

![2022-08-29_22-22_1](https://user-images.githubusercontent.com/69427753/187291459-6a6bb9de-aad1-4d60-93dd-7ce1a0098407.png)

To unban a user, use ``unban [#memo] [user]``.

![2022-08-29_22-26](https://user-images.githubusercontent.com/69427753/187292033-08919534-e5df-4b2d-b1bd-927e4c1a8507.png)

## Modes and mode locks
With chanServ's ``mode`` command you can set any mode available on the server on the memo, not just basic ones like invite-only and hidden. Use ``mode [#memo] set [+mode]`` to set a mode on the memo.

![2022-08-29_22-05](https://user-images.githubusercontent.com/69427753/187288576-85924f69-1773-4c2a-8f34-239801164d12.png)

![2022-08-29_22-05_1](https://user-images.githubusercontent.com/69427753/187288582-ea03eeeb-8a27-425b-8586-5d29d975d886.png)

A more useful feature is to set modes permanently with ``mode lock``, this way a mode stays even after a memo is emptied out, and normal channel OPs won't be able to change it. This helps ensure secret/invite-only memos don't accidentally become public. To set a memo to be permanently invite only, use ``mode #memo lock add +i``, to set a memo to be permanently hidden, use ``mode #memo lock add +s``.

![2022-08-29_22-10](https://user-images.githubusercontent.com/69427753/187289368-a7a00f75-753c-4cf9-8fc6-01ccdf115991.png)

![2022-08-29_22-10_1](https://user-images.githubusercontent.com/69427753/187289377-98780de6-08fd-47dd-aa13-97b2f55c8e15.png)

![2022-08-29_22-10_2](https://user-images.githubusercontent.com/69427753/187289386-6974dafb-34d7-45f6-9790-c7b1c6fce0ea.png)

For a full list of available modes see the list in the [UnrealIRCd documentation](https://www.unrealircd.org/docs/Channel_Modes#Channel_settings). Message ``help mode`` to chanServ to see a full write-up on the command's usage.

## Access
To make other chums moderators of the memo, use the ``access`` command, this user should also have registered. The command is: ``access [#memo] add [user] [level]``, with level being the level of permissions to grant the user. The most useful available levels are ``autoop``![](https://pesterchum.online/img/op.png), ``autoprotect``![](https://pesterchum.online/img/admin.png), ``autoowner``![](https://pesterchum.online/img/founder.png).

![2022-08-29_22-38](https://user-images.githubusercontent.com/69427753/187294521-c61e8a59-159d-4b87-a2dc-6a406a3a7c5a.png)

![2022-08-29_22-39](https://user-images.githubusercontent.com/69427753/187294529-88433b88-68be-4d5b-9437-713486d8ca8f.png)
