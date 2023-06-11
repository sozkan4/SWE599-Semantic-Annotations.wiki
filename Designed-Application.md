
Cinenote is a web-based application that facilitates collaborative annotation and discussion on documents and web resources. It follows a client-server architecture, with separate components for the application server and the annotation server.

The application server handles core functionality such as user authentication, document management, and rendering the user interface. It communicates with the annotation server, which manages the storage and retrieval of annotations through a RESTful API.

Cinenote integrates AnnotatorJS, an open-source JavaScript library, to provide powerful annotation capabilities. AnnotatorJS allows users to create, view, edit, and delete annotations within the application. It seamlessly integrates with the user interface, providing intuitive annotation controls and features.

Annotations created by users are stored in a relational database, associating them with the relevant content. AnnotatorJS retrieves and displays annotations based on the context of the document or web resource, allowing users to see existing annotations and engage in discussions.

Cinenote also utilizes the Wikidata API to fetch relevant data and integrates it into the user interface. This integration enriches the annotation experience by providing additional information about entities such as films, actors, directors, and other relevant topics.

By developing the annotation functionality from scratch, Cinenote ensures complete control over the annotation process, meeting the specific needs of the application. It also adheres to W3C standards, utilizing the Web Annotation Data Model for compatibility and interoperability with other systems.

The combination of AnnotatorJS, the annotation server, and the application server in Cinenote provides increased scalability, improved security, and flexibility. Users can collaboratively annotate and discuss documents and web resources, enhancing collaboration and knowledge sharing within the application.




