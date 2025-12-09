# 🛒 Amazon Fresh – SQL Data Engineering & Analytics

This project simulates an end-to-end **data engineering and analytics** pipeline for an online grocery platform (Amazon Fresh-style).

## 🎯 Objectives
- Design a relational database schema  
- Clean and validate raw data  
- Normalize tables to 3NF  
- Enforce PK/FK and CHECK constraints  
- Generate business insights using SQL  

## 🗂️ Database Design
Main tables:
- `customers`
- `orders`
- `products`
- `suppliers`
- `order_details`
- `reviews`

Includes:
- UUID-based primary keys  
- Foreign key relationships  
- Data type standardization  

## 🧹 Data Cleaning & Governance
- Removed invalid/malformed IDs using regex  
- Fixed missing UUIDs using generated keys  
- Standardized dates and numeric fields  
- Backed up problematic rows into separate tables  
- Ensured no orphan records (orders without customers, etc.)

## 📊 Analysis & Insights
Sample insights:
- High-value customers (₹5000+ total spend)  
- Top-selling product categories  
- Supplier stock distribution  
- Prime member % by city  

## 🛠️ Tech Stack
- PostgreSQL  
- SQL (DDL, DML, Constraints, Window Functions)  
- dbdiagram.io  

## 📁 Files
- `scripts/` – SQL scripts for schema, cleaning, and analysis  
- `erd/` – ERD diagram image (database structure)  
- `notes/` – Documentation and summary of insights  
