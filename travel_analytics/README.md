Welcome to your new dbt project!

## Power BI reporting

Use Power BI on top of the Snowflake gold layer, not the bronze or silver layers.

- Primary reporting table: `AIRBNB.GOLD.FACT`
- Optional drill-through table: `AIRBNB.GOLD.OBT`
- Recommended connector: Power BI Desktop Snowflake connector

If you add new business metrics, keep them in the gold layer first, then expose them to Power BI from the same schema.

### Using the starter project

Try running the following commands:
- dbt run
- dbt test


### Resources:
- Learn more about dbt [in the docs](https://docs.getdbt.com/docs/introduction)
- Check out [Discourse](https://discourse.getdbt.com/) for commonly asked questions and answers
- Join the [chat](https://community.getdbt.com/) on Slack for live discussions and support
- Find [dbt events](https://events.getdbt.com) near you
- Check out [the blog](https://blog.getdbt.com/) for the latest news on dbt's development and best practices
