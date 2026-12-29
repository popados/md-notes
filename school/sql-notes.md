
<!-- markdownlint-disable MD031 -->
<!-- markdownlint-disable MD032 -->
<!-- markdownlint-disable MD033 -->
<!-- markdownlint-disable MD036 -->
<!-- markdownlint-disable MD041 -->
<div id="top-of-doc"></div>

# Readme File | sql-notes | November/27/2026 |

[Github](https://github.com/popados) | [Jump to End](#end-of-doc)

***

## Specifications

***

### DayNum | x/x/20xx - Today

***

### Day 001 | 11/27/2026 - Friday

```sql server
SELECT S.SaleID, S.ProductID, S.ItemSize, S.Quantity, S.SalePrice, P.*
FROM SaleItem S
JOIN Product P
ON P.ProductID = S.ProductID
AND Color = 'Green'
AND Category = 'sneakers'
ORDER BY S.SaleID;SELECT S.SaleID, S.ProductID, S.ItemSize, S.Quantity, S.SalePrice, P.*
FROM SaleItem S
JOIN Product P
ON P.ProductID = S.ProductID
AND Color = 'Green'
AND Category = 'sneakers'
ORDER BY S.SaleID;
```

![SQL Query](../img/sql-practice/query-assignment-Q-02.png)

## End of Document

***

[Jump to Top](#top-of-doc)

<div id="end-of-doc"></div>

<details>
<summary>
Notes :
</summary>
</details>
