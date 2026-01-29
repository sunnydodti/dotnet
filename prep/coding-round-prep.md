# Coding Round Preparation

[Back to Index](README.md)

## Topics Checklist
1.  **Arrays & Strings**: Sliding Window, Two Pointers.
2.  **HashMap**: Fast lookups, counting frequencies.
3.  **Stack/Queue**: Parentheses, processing order.
4.  **SQL**: Joins, Group By, Having, Subqueries.

## Common Problems & Concepts

### 1. Two Sum (HashMap)
Find two numbers in array that add up to target.
- **Concept**: Use a Dictionary to store `target - current_number` as you iterate. O(n) time.

### 2. Valid Parentheses (Stack)
Check if `()[]{}` are valid.
- **Concept**: Push open brackets to Stack. When closing bracket appears, Pop and check if matches. If Stack empty at end, valid.

### 3. Async Coding
Write a method to fetch urls in parallel.
```csharp
public async Task<string[]> FetchUrlsAsync(List<string> urls) {
    using var client = new HttpClient();
    var tasks = urls.Select(url => client.GetStringAsync(url));
    return await Task.WhenAll(tasks);
}
```

### 4. SQL Practice
Find duplicate emails.
```sql
SELECT Email 
FROM Person 
GROUP BY Email 
HAVING COUNT(Email) > 1;
```
