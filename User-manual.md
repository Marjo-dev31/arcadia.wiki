# User Manual for Arcadia

Arcadia is a web application for a zoo in Britain (France). 
It allows you to see or manage all information to prepare a visit and to make animal track.

## Parts

There are 2 parts: 
* front-office (for all visitors)
* back-office (for administrator, employee and veterinarian only)

### Front-office:
This part allow you to see information to discover zoo.

There is a menu (navbar) to navigate pages. 
There are several pages:
 * 'Accueil': Groups in order a presentation of the zoo by the director, an accordion to show different images on mouse-over, a link to 'Habitats' page, a link to 'Services' page, a reviews section (the button '+ d'avis' show random review), a button 'cliquant  ici' displays a form to submit a new review.

* 'Habitats': Displays all habitats with photo and title. 
Click on title displays a description and an animal list.
Click on animal opens a dialog with ID-card of the animal and adds +1 to the animal's click count.

* 'Services': Groups schedule, opening days and all services describe by a photo, a title and a description.

* 'Contact': Displays a form with title, text and email input to send an email to the employee.

* 'Connexion': Displays a form with email and password. Allows administrator, veterinarians and employees to access back-office.

### Back-office: 
This part is only access after connection. The connection is authorized for 3 hours.

The menu is different with a new button 'Espace Personnel' and the button 'Déconnexion' replace 'Connexion'
There are several section:
* 'Horaires': Displays a form to modify schedule and opening days.

* 'Services', 'Habitats', 'Animaux': Display a table with all data.
Click on edit icon displays a form to modify the data of the line.
Click on trash icon deletes the line.
Click on X icon deletes the image.
Click on Choose File button opens a window to choose a image file and adds this image.
Below the table, click on the + icon displays a form to add new line with new data. 
Click on - icon removes the form.

* 'Compte-rendu vétérinaire', 'Compte-rendu employé': Display a form to choose an animal and show a table with all its reports.
Click on edit icon displays a form to modify the data of the line.
Click on trash icon deletes the line.
Below the table, click on the + icon displays a form to add new line with new data. 
Click on - icon removes the form.
You can sort the reports by date in the head of the column date.

* 'Modulation des avis': Displays a table with all reviews make by visitors on home page. 
Click on the cloud icon allows you to moderate the review (published or unpublished).

* 'Création de compte': Displays a form to create a new account

* 'Popularité des animaux': Displays a table with all animal first name and the click account. In the head of column click, you can sort by order ascending or descending.

## Roles
Connected users have different rights depending on their role.

* Administrator:
    - See: all sections.
    - Rights: Manage (= Create, Read, Update and Delete) 'Horaires', 'Services', 'Habitats' and 'Animaux'; moderation of reviews; create account for veterinarians and employees; create an animal to count click event.

* Veterinarian:
    - See: 'Compte-rendu vétérinaire', 'Compte-rendu employé', 'Popularité des animaux'.
    - Rights: Manage (= Create, Read, Update and Delete) veterinarian reports and habitats comments.

* Employee:
    - See: 'Services', 'Compte-rendu vétérinaire', 'Compte-rendu employé', 'Modulation des avis'.
    - Rights: Manage (= Create, Read, Update and Delete) employee reports and services; moderation of reviews.

## Elements

* Button: All buttons are disabled if the form is not valid. All button change on mouse-over.
* Link: All links change on mouse-over.
* Form: All input in form have an attribute 'required' and some rules to be valid (email pattern, password pattern, ...)
If there is an error in an input, an alert message is display.
* Menu: On screen <768 pixels, the menu is replace by a burger-menu. Click on burger-menu displays a list of links to navigate pages.
* Footer: On all pages, the footer displays address, schedule and a link to 'Contact' page.




 
