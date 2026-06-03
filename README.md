# Web Infrastructure Design

## Description

This project focuses on designing and explaining different web infrastructures used to host the website `www.foobar.com`.

The goal is to understand how the main components of a web stack work together, including DNS, servers, web servers, application servers, databases, load balancers, firewalls, HTTPS, monitoring, redundancy, and scaling.

Each task contains a whiteboard diagram that represents a specific infrastructure. The diagrams are used to explain the purpose of each component, the request flow, and the main limitations of the architecture.

## Learning Objectives

By the end of this project, I should be able to explain:

* What a server is
* What a web server is
* What an application server is
* What a database is
* What DNS is
* What a load balancer is
* What a firewall is
* What HTTPS is used for
* What monitoring is used for
* What a single point of failure is
* What system redundancy means
* How to scale a web infrastructure
* The meaning of LAMP, SPOF, and QPS

## Project Tasks

### 0. Simple Web Stack

The first diagram represents a basic one-server web infrastructure.

The website `www.foobar.com` is hosted on a single server with the IP address `8.8.8.8`.

This server contains:

* Nginx web server
* Application server
* Application files / codebase
* MySQL database

The DNS record `www.foobar.com` points to the server IP address using an A record.

This infrastructure is simple, but it has several issues:

* It has a single point of failure because everything is hosted on one server.
* It can cause downtime during maintenance or deployment.
* It cannot scale well if too much traffic reaches the server.

### 1. Distributed Web Infrastructure

The second diagram represents a distributed web infrastructure with three servers.

This infrastructure adds:

* One HAProxy load balancer
* Two backend servers
* One Nginx web server on each backend server
* One application server on each backend server
* One set of application files / codebase on each backend server
* One MySQL database on each backend server

The load balancer distributes incoming traffic between the two backend servers using the Round Robin algorithm.

The database setup uses a Primary-Replica architecture:

* The Primary database handles write operations.
* The Replica database copies data from the Primary and can be used for read operations.

This infrastructure improves availability and traffic distribution, but it still has some issues:

* The load balancer is a single point of failure.
* The MySQL Primary database is a single point of failure for write operations.
* There is no firewall.
* There is no HTTPS.
* There is no monitoring.

### 2. Secured and Monitored Web Infrastructure

The third diagram improves the distributed infrastructure by adding security and monitoring.

This infrastructure adds:

* Three firewalls
* One SSL certificate for `www.foobar.com`
* Three monitoring clients

The SSL certificate allows the website to serve encrypted traffic over HTTPS.

The firewalls filter incoming and outgoing traffic based on security rules. They help reduce unauthorized access and protect the infrastructure.

The monitoring clients collect metrics and logs from the servers and send them to a monitoring service such as Sumologic or another monitoring platform.

Monitoring can be used to track:

* CPU usage
* Memory usage
* Disk usage
* Network traffic
* Service health
* Nginx logs
* Application logs
* MySQL metrics

To monitor the web server QPS, the monitoring client can collect Nginx access logs or Nginx metrics and count the number of HTTP requests per second.

This infrastructure is more secure and observable, but it still has some issues:

* SSL termination at the load balancer means traffic may be decrypted before reaching the backend servers.
* Only one MySQL server can accept write operations.
* Having the web server, application server, and database on the same servers can create resource contention and make independent scaling harder.

### 3. Scale Up

The fourth diagram represents a scaled-up infrastructure where the main components are separated into dedicated servers.

This infrastructure adds:

* One additional server
* One additional HAProxy load balancer
* A load balancer cluster
* A dedicated web server
* A dedicated application server
* A dedicated database server

The second HAProxy load balancer is configured as a cluster with the first one. This helps avoid having the load balancer as a single point of failure.

The components are split so that each server has a clear role:

* The web server runs Nginx and handles HTTP/HTTPS requests.
* The application server runs the backend logic and uses the application files / codebase.
* The database server runs MySQL and stores the application data.

Splitting the components makes the infrastructure easier to scale, maintain, secure, and optimize.

## Repository Structure

```text
holbertonschool-system_engineering-devops/
├── README.md
└── web_infrastructure_design/
    ├── 0-simple_web_stack
    ├── 1-distributed_web_infrastructure
    ├── 2-secured_and_monitored_web_infrastructure
    └── 3-scale_up
```

Each task file contains the link to the screenshot of the corresponding whiteboard diagram.

## Author

Morgane
