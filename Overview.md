The Mercy system is a NodeJS web application that uses a MySQL database for data storage. It is designed to run on a server, preferably as a service if in a production setting. Users access the system via web browsers from laptops/desktops or tablets using connections secured by SSL.

## NodeJS and Major Third-party Modules

- [Express 3.x](http://expressjs.com/)
- [Bookshelf](http://bookshelfjs.org/)
   - An ORM
- [Passport](http://passportjs.org/)
   - Authentication
- [PdfKit](http://pdfkit.org/)
   - Report output in PDF format.

See [Installation](./Installation) for installation details.

## MySQL Change Logs

For tables involving patient information, all changes are stored in separate log tables preserving the following information:

- Who made the change
- What was changed in each record
- At what time the change was made
- If the user is in the attending role, who the supervisor was

All changes are preserved indefinitely and allow the reconstruction of historical changes made to a patient's records over time.

At the current time, the user interface to access and view/print these historical changes is partial and rudimentary at best - there is a lot more work that needs to be done to allow the users in the supervisor role convenient access to the information. In spite of this, the historical information is being preserved even if the access to it is not yet convenient.





