Architecture – English Version
Overview

This project implements a container-based web application composed of three main parts: Shlink API, Web UI, and a relational database. The architecture follows a stateless design for application components and is intended to be tested locally using Docker before deploying to AWS.

The project is split into two phases:

Local Development & Testing with Docker Compose

Cloud Deployment with Terraform & AWS Managed Services

Phase 1: Local Development (Docker Compose)
Core Components

Shlink API

Provides URL shortening and redirection functionality

Exposes a REST API on port 8080

Stateless; relies entirely on the database for persistence

Runs in a Docker container

Web UI

Admin interface to manage short URLs

Communicates with the Shlink API via HTTP

Exposes UI on port 3000

Stateless; runs in a Docker container

Database (MySQL)

Stores persistent data such as URLs, metadata, and configuration

Stateful; runs in a Docker container

Uses a Docker volume for persistence

Flow Diagram
Browser / Client
        |
        |  Web UI (http://localhost:3000)
        v
  +-----------------+
  |  shlink-web     |
  +-----------------+
        |
        | API calls
        v
  +-----------------+
  |  shlink-api     | (http://localhost:8080)
  +-----------------+
        |
        | DB queries
        v
  +-----------------+
  |  shlink-db      | (MySQL 3306)
  +-----------------+

Notes

Environment Variables in .env configure database credentials and API URLs

Testing: Use curl or Web UI to verify endpoints

Containers are stateless except the database

Phase 2: Cloud Deployment (Terraform + AWS)
Core Components in AWS

Shlink API & Web UI

Deployed as ECS Tasks (Fargate or EC2)

Stateless; scalable horizontally

Environment variables are configured via SSM Parameter Store or Secrets Manager

Database

Persistent storage via Amazon RDS (MySQL or PostgreSQL)

Networking

Application Load Balancer (ALB) for traffic

VPC, subnets, security groups

Cloud Flow
Internet
   |
   v
+------------------+
|  ALB / Nginx     |
+------------------+
        |
        v
  +-----------------+
  |  ECS Shlink API |
  +-----------------+
        |
        v
  +-----------------+
  |  RDS Database   |
  +-----------------+

Notes

Stateless services allow automatic scaling and failover

HTTPS and domain configuration handled at ALB level

Terraform used for infrastructure as code

Architecture – Version Shqipe
Përmbledhje

Ky projekt implementon një aplikacion web bazuar në konteniera, i përbërë nga tre komponentë kryesorë: Shlink API, Web UI, dhe një databazë relacional. Arkitektura është stateless për pjesët e aplikacionit dhe synon të testohet lokalisht me Docker para se të vendoset në AWS.

Projekti ndahet në dy faza:

Zhvillimi Lokal & Testimi me Docker Compose

Deploy në Cloud me Terraform & Shërbime të Menaxhuara AWS

Faza 1: Zhvillimi Lokal (Docker Compose)
Komponentët Kryesorë

Shlink API

Ofron funksionalitet për short URL dhe redirection

API REST në portin 8080

Stateless; përdor databazën për ruajtje

Ekzekutohet në Docker container

Web UI

Ndërfaqe për menaxhimin e short URL

Komunikon me Shlink API përmes HTTP

UI hapet në portin 3000

Stateless; ekzekutohet në Docker container

Database (MySQL)

Ruajt të dhënat e URL-ve, metadata, konfigurim

Stateful; ekzekutohet në Docker container

Përdor volum Docker për ruajtje

Diagrami i Fluksit
Browser / Klienti
        |
        |  Web UI (http://localhost:3000)
        v
  +-----------------+
  |  shlink-web     |
  +-----------------+
        |
        | Kërkesat API
        v
  +-----------------+
  |  shlink-api     | (http://localhost:8080)
  +-----------------+
        |
        | Kërkesat DB
        v
  +-----------------+
  |  shlink-db      | (MySQL 3306)
  +-----------------+

Shënime

Variable mjedisi .env konfiguruesi kredencialet e DB dhe URL e API

Testimi: curl ose Web UI për verifikim endpoint

Përveç databazës, të gjitha containers janë stateless

Faza 2: Deploy në Cloud (Terraform + AWS)
Komponentët në AWS

Shlink API & Web UI

Deploy në ECS Tasks (Fargate ose EC2)

Stateless; i shkallëzueshëm horizontalisht

Variable mjedisi konfigurohen me SSM Parameter Store ose Secrets Manager

Database

Ruajtje persistente në Amazon RDS (MySQL ose PostgreSQL)

Networking

Application Load Balancer për trafikun

VPC, subnets, security groups

Diagrami i Fluksit në Cloud
Internet
   |
   v
+------------------+
|  ALB / Nginx     |
+------------------+
        |
        v
  +-----------------+
  |  ECS Shlink API |
  +-----------------+
        |
        v
  +-----------------+
  |  RDS Database   |
  +-----------------+

Shënime

Services stateless lejojnë scaling dhe failover automatik

HTTPS dhe domain konfigurohet në ALB

Terraform përdoret për infrastrukturën si kod
