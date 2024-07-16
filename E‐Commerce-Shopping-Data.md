* What was Customer Rating? And was the product delivered on time?

A: So, the average rate for the customer is 2.9. And, I also divided by gender to see if there is any difference. Therefore, in code 2, you can see the data group by the gender, however there is no significant different between genders.
```SQL
SELECT AVG(customer_rating) AS avg_rate
FROM celtic-ego-423512-h2.ecommerce_shipping.order_data
```

```SQL
SELECT Gender,AVG(customer_rating) AS avg_rate
FROM celtic-ego-423512-h2.ecommerce_shipping.order_data
GROUP BY Gender
```
So, the average rate for the customer is 2.9. And, I also divided by gender to see if there is any difference. Therefore, in code 2, you can see the data group by the gender, however there is no significant different between genders.

* Is Customer query is being answered?
* If Product importance is high. having higest rating or being delivered on time?