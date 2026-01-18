# Supply Chain Intelligence Platform

The Supply Chain Intelligence Platform is an interactive web application that enables users to analyze part-to-supplier relationships, assess supply-chain risk, and forecast demand using graph analytics and AI-powered reasoning.

The system combines graph databases, data warehousing, and large language models to provide a unified view of supply-chain structure, risk, and demand trends through both visual and conversational interfaces.


## Features

- Interactive visualization of part–supplier relationships using a graph-based model  
- AI-generated risk summaries for parts and suppliers  
- Historical demand analysis and short-term demand forecasting  
- Natural-language querying through a conversational AI interface  
- Persistent storage of structured and historical supply-chain data  


## Architecture Overview

The platform follows a modular, service-oriented architecture:

- A React-based frontend for graph visualization and user interaction  
- A Python Flask backend exposing REST APIs for analytics and AI queries  
- Neo4j graph database for modeling and querying part–supplier relationships  
- Snowflake data warehouse for storing and analyzing historical demand data  
- AI-powered reasoning and forecasting using AWS Bedrock and LLM agents  


## Core Components

### Graph Analytics
- Models supply-chain relationships as a graph of parts and suppliers  
- Enables traversal-based queries such as dependency analysis and traceability  
- Supports interactive exploration via a force-directed graph UI  

### Risk Analysis
- Generates AI-powered risk summaries for selected parts or suppliers  
- Uses contextual graph and historical data to identify potential vulnerabilities  

### Demand Forecasting
- Stores historical demand data in Snowflake  
- Produces short-term demand forecasts using AI models  
- Exposes forecasts through REST APIs and the UI  

### Conversational Interface
- Supports natural-language queries about risk, traceability, and demand  
- Maintains conversational context using session identifiers  
- Backed by an AWS Bedrock Agent for tool-based reasoning  


## Tech Stack

### Frontend
- React  
- react-force-graph-2d  

### Backend
- Python  
- Flask  

### Data & Storage
- Neo4j Aura (Graph Database)  
- Snowflake (Data Warehouse)  

### AI & Agents
- AWS Bedrock (Claude 3.5 Haiku)  
- AWS Bedrock Agents  


## Getting Started

### Prerequisites
- Python 3.9 or higher  
- Node.js 18 or higher  
- Neo4j Aura instance  
- Snowflake account  
- AWS account with Bedrock access  
