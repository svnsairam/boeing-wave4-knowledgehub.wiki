In Sprint 2 review meeting, we will be demonstrating the following:
## Domain Expert Logging in and Uploading PDF Documents and The system generating the knowledge graph
## User Conversing with the System Bot
## User Query Processed by NLP System


### User Stories:

1. The system should be able to extract PDF and publish to Kafka.
2. The system should have a micro service to extract paragraphs from text.
3. The system should have a micro service to analyse paragraphs for concept and intent.
4. As a Admin I should be able to drag and drop PDF file or upload to the system.
5. The system should have a micro service that accepts drive link to crawl for PDF documents and upload it to 
    amazon S2.
6. The system should have a micro service to populate the ontology with knowledge nodes.
7. Authentication/JWT validation should be done at API gateway.
8. The system should have a micro service to process search queries for concepts and Intents.
9. The system should able to make conversation with users (Dailog flow).
10. The system should maintain a in-memory cache of graph that is synchronised on daily basis.
11. The system should be deployed and accessible on AWS.

