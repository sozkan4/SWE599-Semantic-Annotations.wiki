## Requirements of the Application

* User authentication: Users should be able to register, log in, and log out.
The App Server handles user authentication and authorization using Django’s
built-in authentication system. It ensures secure access to user-specific features
and protects sensitive user data.

* Movie listing: Users should be able to browse through a list of movies.
The App Server provides RESTful API endpoints to allow communication with
external services or clients. These endpoints enable functionalities such as creat-
ing posts, commenting on posts, and retrieving user-specific information.

* Movie details: Users should be able to view detailed information about a se-
lected movie.
The App Server uses a database, PostgreSQL, to persist application data. The
models defined in Django are mapped to database tables, allowing for efficient
storage and retrieval of user accounts, posts, comments, and other relevant infor-
mation.

* Annotation creation: Users should be able to create text and image annota-
tions on movie data.
The Annotation Server is responsible for managing annotations associated with
posts in the Cinenote application. It handles the creation, retrieval, update, and
deletion of annotations. The Annotation Server operates independently from the
App Server and communicates with it through API calls.

* Annotation storage: Annotations should be stored in a database and associ-
ated with the relevant movie and user.
The Annotation Server has its own database, separate from the App Server’s
database, to store annotation-related information. It may utilize a database
system PostgreSQL to store and manage annotations efficiently.

* Wikidata integration: The Cinenote application incorporates Wikidata inte-
gration to enhance its annotation functionality. Wikidata is a free and open
knowledge graph that provides structured data about various topics, including
movies, actors, directors, and more. By integrating Wikidata, Cinenote is able to
vii
enrich the annotation experience by providing additional context and information
related to the content being annotated.

* Compliance with W3C standards: Cinenote is designed with compliance
to W3C (World Wide Web Consortium) standards in mind. The application
adheres to the basic web standards recommended by W3C to ensure compatibility,
accessibility, and interoperability.