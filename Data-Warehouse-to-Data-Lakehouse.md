2️⃣ Data Warehouse → Lakehouse
🛠 Goal: Offload expensive analytics from Snowflake/Redshift to Databricks for cost-efficient scalability.
🔧 Key Techniques: Query federation, Delta Live Tables, caching.

🚀 Example: Query Snowflake & Save in Delta Lake
python
Copy
Edit
# Read from Snowflake
df = spark.read \
    .format("snowflake") \
    .option("sfURL", "https://your-snowflake-url") \
    .option("sfDatabase", "TELECOM_DB") \
    .option("sfSchema", "PUBLIC") \
    .option("sfWarehouse", "COMPUTE_WH") \
    .option("sfRole", "ACCOUNTADMIN") \
    .option("user", "your_user") \
    .option("password", "your_password") \
    .option("query", "SELECT * FROM order_failures") \
    .load()

# Write to Databricks Delta Lake
df.write.format("delta").mode("append").save("/mnt/delta/order_failures")
✅ Scalability Achieved:

Lower compute costs by running queries in Databricks instead of Snowflake.

Photon Engine speeds up performance.

Caching & materialized views reduce query times.