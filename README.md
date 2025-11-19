# ES|QL Cheat Sheet

A comprehensive reference guide for Elasticsearch Query Language (ES|QL) - Elasticsearch's powerful piped query language for data exploration and analysis.

## Overview

ES|QL is Elasticsearch's new query language that uses a piped syntax (similar to Unix pipes) to chain commands together for data transformation and analysis. This cheat sheet provides quick reference to all essential ES|QL commands, functions, and patterns.

## What's Included

### Core Concepts
- Basic query structure and syntax
- Source commands (FROM, ROW)
- Processing commands (KEEP, DROP, RENAME)
- Metadata handling

### Data Operations
- Filtering with WHERE clause
- Sorting and limiting results
- Grouping and aggregations
- Document selection

### Functions Library
- **String Functions**: CONCAT, SUBSTRING, REPLACE, SPLIT, TRIM, UPPER, LOWER, and more
- **Mathematical Functions**: ABS, ROUND, FLOOR, CEIL, POW, SQRT, LOG, and more
- **Date/Time Functions**: DATE_EXTRACT, DATE_TRUNC, DATE_FORMAT, DATE_DIFF, NOW
- **Type Conversions**: TO_STRING, TO_INTEGER, TO_DOUBLE, TO_BOOLEAN, TO_DATETIME, TO_IP
- **Conditional Functions**: CASE, COALESCE
- **Array Functions**: MV_COUNT, MV_SUM, MV_AVG, MV_CONCAT, MV_DEDUPE

### Advanced Features
- **Aggregations**: COUNT, SUM, AVG, MIN, MAX, MEDIAN, PERCENTILE, COUNT_DISTINCT
- **Join Operations**: ENRICH (ES|QL's approach to joining data)
- **Time Series Analysis**: Date bucketing and time-based grouping
- **Advanced Patterns**: Window functions, pivoting, cohort analysis, anomaly detection

### Real-World Examples
- User activity dashboards
- E-commerce sales reports
- Security log analysis
- Application performance monitoring
- Data cleaning and transformation

## Usage

All commands can be run directly in Kibana Dev Tools or through the Elasticsearch API. Simply copy the examples and modify parameters as needed.

### Example Query
```esql
FROM logs-*
| WHERE @timestamp >= NOW() - 24 hours
| EVAL hour = DATE_TRUNC("hour", @timestamp)
| STATS 
    event_count = COUNT(),
    unique_users = COUNT_DISTINCT(user_id)
  BY hour, log_level
| SORT hour DESC
| LIMIT 100
```

## Key Features

✅ **Comprehensive Function Reference** - Every ES|QL function with examples  
✅ **Join Operations** - Complete guide to ENRICH for joining data  
✅ **Real-World Examples** - Production-ready queries for common use cases  
✅ **Best Practices** - Tips and patterns for optimal query performance  
✅ **SQL Comparison** - Quick reference for SQL users transitioning to ES|QL  

## Quick Reference

| Task | ES|QL Command |
|------|--------------|
| Select data | `FROM index` |
| Filter rows | `WHERE condition` |
| Select fields | `KEEP field1, field2` |
| Remove fields | `DROP field1, field2` |
| Create calculated field | `EVAL new_field = expression` |
| Sort results | `SORT field DESC` |
| Limit results | `LIMIT n` |
| Group and aggregate | `STATS agg_func() BY field` |
| Join data | `ENRICH policy ON field` |

## Requirements

- Elasticsearch 8.11+ (ES|QL was introduced in 8.11)
- Kibana Dev Tools or Elasticsearch API access

## Resources

- [Official ES|QL Documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/esql.html)
- [ES|QL Functions Reference](https://www.elastic.co/guide/en/elasticsearch/reference/current/esql-functions.html)
- [Enrich Processor Guide](https://www.elastic.co/guide/en/elasticsearch/reference/current/enrich-processor.html)

## Contributing

Feel free to submit issues or pull requests to improve this cheat sheet!

-----

**Note**: ES|QL is actively evolving. Always check the official Elasticsearch documentation for the latest features and updates.

*Last Updated: November 2024*
