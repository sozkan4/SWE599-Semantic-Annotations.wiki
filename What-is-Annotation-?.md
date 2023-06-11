**Annotation** is a feature that allows users to add comments or additional information to online content such as photos, documents, products, or comments. It enables users to provide context, insights, or opinions related to the content they are annotating. Annotations can be hosted within the same website or by external parties, providing a collaborative and interactive layer on top of the original content.

In CineNote Web Annotation Data Model will be used as standart. Basic annotation model shown below;

```
  `"@context": "http://www.w3.org/ns/anno.jsonld",`
  `"id": "http://example.org/anno1",`
  `"type": "Annotation",`
  `"body": "http://example.org/post1",`
  `"target": "http://example.com/page1"`
```


![Screen Shot 2023-06-11 at 11 46 25](https://github.com/sozkan4/SWE599-Semantic-Annotations/assets/35579090/dfcc693c-062d-4d8d-a0dd-c9e3dfcd046f)



The standart parts of the annotations given below ( W3C )

![image](https://github.com/sozkan4/SWE599-Semantic-Annotations/assets/35579090/7fee6f1b-86a0-416f-a133-bb5a0ca708a0)

**Semantic annotation** is a process of adding metadata or descriptive information to textual or multimedia content to enhance its meaning and facilitate better understanding and retrieval. It involves attaching semantic labels, tags, or annotations to specific parts of the content, such as entities, concepts, relationships, or events, thereby adding valuable context and knowledge to the original data.

Semantic annotations provide a deeper level of understanding by associating structured information with unstructured content. These annotations enable machines and software systems to interpret and process the content more effectively, leading to improved search, analysis, and knowledge discovery.

In the context of the movie annotation app, semantic annotations provide a way to enrich movie information with additional metadata, such as genre, director, actors, release date, and more. These annotations enhance the searchability and discoverability of movies, enable advanced filtering and recommendation systems, and support collaborative information sharing and exploration.

By leveraging semantic annotations, the movie annotation app empowers users to delve deeper into the movie data, gain insights, and make meaningful connections between different movies based on shared attributes or relationships. It brings a semantic layer to the content, enabling a more intelligent and interactive movie browsing experience.

## Resources;

[W3C Web Annotation Data Model](https://www.w3.org/TR/annotation-model/#:~:text=An%20Annotation%20is%20a%20rooted,have%201%20or%20more%20Targets)

