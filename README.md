# Intelligent Partner Transaction & Event Analytics Platform

## Overview
This project demonstrates an enterprise-grade, event-driven analytics platform
used to ingest high-volume partner transaction and operational events,
process them reliably, and generate business insights using AI.

## Business Problem
A B2B platform integrates with multiple external partners that send
high-volume events with different schemas and reliability.
The platform must ensure reliable ingestion, scalable analytics,
and meaningful business insights.

## High-Level Architecture
Partner APIs/Webhooks
→ Azure Functions (C#)
→ Azure Service Bus (Topics)
→ Microsoft Fabric (Lakehouse)
→ Analytics & AI Insights

## Key Technologies
- Azure Functions (.NET / C#)
- Azure Service Bus
- Microsoft Fabric (Lakehouse, OneLake)
- Azure OpenAI
- Python (Analytics & AI)

## Project Status
🚧 In progress – foundation phase
