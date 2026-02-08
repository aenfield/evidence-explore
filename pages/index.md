---
title: Welcome to Evidence
---

<Details title='How to edit this page'>

This page can be found in your project at `/pages/index.md`. Make a change to the markdown file and save it to see the change take effect in your browser.

</Details>

```sql customer_names
SELECT
  DISTINCT(CONCAT(LastName, ', ', FirstName, ' ', MiddleName)) AS Name
FROM azure_sql.customers
ORDER BY
  Name
```

<DataTable data={customer_names} />

```sql orders_by_month
select
    date_trunc('month', order_datetime) as month,
    count(*) as num_orders,
    sum(sales) as sales,
    sum(sales) / count(*) as aov,
    lag(sum(sales)) over (order by month) as prev_month_sales,
    lag(count(*)) over (order by month) as prev_month_orders,
    lag(sum(sales) / count(*)) over (order by month) as prev_month_aov,
    sum(sales) / prev_month_sales - 1 as sales_growth,
    num_orders / prev_month_orders - 1 as order_growth,
    aov / prev_month_aov - 1 as aov_growth
from needful_things.orders
where order_datetime between '2020-01-01' and '2021-01-01'
group by 1
order by 1 desc
```

<BigValue 
  data={orders_by_month} 
  value=sales 
  sparkline=month
  sparklineType=area
  comparison=sales_growth
  comparisonFmt=pct1
  comparisonTitle="MoM growth"
  downIsGood=false
/>
<BigValue 
  data={orders_by_month} 
  value=sales_growth 
  fmt=pct1
  sparkline=month
  sparklineType=area
/>

```sql categories
  select
      category
  from needful_things.orders
  group by category
```

<Dropdown data={categories} name=category value=category>
    <DropdownOption value="%" valueLabel="All Categories"/>
</Dropdown>

<Dropdown name=year>
    <DropdownOption value=% valueLabel="All Years"/>
    <DropdownOption value=2019/>
    <DropdownOption value=2020/>
    <DropdownOption value=2021/>
</Dropdown>

```sql orders_by_category
  select
      date_trunc('month', order_datetime) as month,
      sum(sales) as sales_usd,
      category
  from needful_things.orders
  where category like '${inputs.category.value}'
  and date_part('year', order_datetime) like '${inputs.year.value}'
  group by all
  order by sales_usd desc
```

<BarChart
    data={orders_by_category}
    title="Sales by Month, {inputs.category.label}"
    x=month
    y=sales_usd
    series=category
/>

## What's Next?

- [Connect your data sources](settings)
- Edit/add markdown files in the `pages` folder
- Deploy your project with [Evidence Cloud](https://evidence.dev/cloud)

## Get Support

- Message us on [Slack](https://slack.evidence.dev/)
- Read the [Docs](https://docs.evidence.dev/)
- Open an issue on [Github](https://github.com/evidence-dev/evidence)
