# [Notea] Software Architecture

## Technologies

The list of technologies we will use to build the application are as follows:

| Technology          | Purpose                | Version  |
| ------------------- | ---------------------- | -------- |
| [TypeScript]              | [Programming Language] | [4.5.4] |
| [Firebase]          | [Database]             | [10.0.0]   |
| [Frontend]          | [Ionic]                | [6.0.0] |
| [Cross-platform Native Runtime]          | [Capacitor]                | [3.0.0] |

## Package Distribution

This is my Package distribution

![Package Distribution](https://cdn.discordapp.com/attachments/770910118673121300/920389344710230056/package.png)

In the **Services** you can find
- *auth.service.ts*
- *authguard.service.ts*
- *local-storage.service.ts*
- *note.service.ts*

In the next page i'll explain the use for each of them, but basically, *auth.service.ts* makes the login, register and the auth functions, *authguard.service.ts* makes that the user couldn't enter in a page without being authenticated, *local-storage.service.ts* allows the App for the local storaging and finally *note.service.ts* makes the CRUD for the Notes with the Database.


