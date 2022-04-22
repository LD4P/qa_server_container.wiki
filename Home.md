## LD4P qa_server_container Documentation

### Overview

This app can be installed using Docker to serve as a Questioning Authority (QA) Server for accessing external authorities. It is part of a larger architecture supporting linked data authority access. See LD4P/linked_data_authorities for more information on the full architecture. From this app, you can send a search query and get back multiple results OR you can fetch a single term.

### Deploying

* [[Deploying Images to ECR]]
* [Deploying an application using the images to AWS](https://github.com/LD4P/qa_server_aws_deploy/wiki) (redirects to LD4P/qa_server_aws_deploy/wiki)
* [[Setting up a development environment]]

### Usage

* [[Accessing through a browser]]
* [[Running validation tests]]

### Major Dependencies

* Docker
* Rails
* LD4P/qa_server
* Samvera/questioning_authority