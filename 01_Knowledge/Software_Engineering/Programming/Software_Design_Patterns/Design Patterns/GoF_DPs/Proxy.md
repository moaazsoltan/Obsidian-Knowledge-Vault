---
tags:
aliases:
created: 2026-02-12 23:35:10
modified: 2026-02-23 20:19:44
visit-later: true
parent:
uid:
---
**Name**: Proxy, Surrogate
**Description**: An object that stands in place of another object altering access to it
**Goal**: Without requiring a change to an interface, provide a way to protect or hide a resource
- $ Reduce load on an original resource 
![[Obsidian_Management/attachments/Pasted image 20260212233820.png|550]]

## Ways to use proxy
- **Remote resources**: 
	- Data available over the internet or data that takes significant time to access.
	- Treat resource as local, abstracting away complexity or time to access
- **Resource Virtualisation**: 
	- Load resources only when they are used
- **Resource Caching**:
	- Opposite of virtualisation
	- Smaller resource but requires significant time to access
- **Resource Protection**:
	- Rate limiting, single threaded access, restrict access via user role

## Proxy with C#
- EF Core Lazy Loading
	- Proxy data classes, lazy loading
- Image Libraries
	- Use proxy to fetch info about image
	- Load image into rendering when its being used.
- Virtual and infinite scrolling
- Role-based access to a resource


## Benefits
- Code request a resource doesn't need to change
	- Proxy has the same interface as the resource
- Long-distance resources can look local
- Expensive resources can be loaded as needed
		- Vast improvement in performance 
- Limited resource access can be accessed simply

## Drawbacks
- Hiding functionality from the caller
	- Caller has no idea they might be making big calls
- Extra layer of indirection
	- Worsens understadnability

## Implementation choices
- Type of proxy
- Type matches to the resource
	- Implements an interface
	- its own pattern
		- Providing different view of the resource
		- Combined with adaptor / Facade / decorator
- Come proxy with other patterns


## Example
Proxy to protest concurrent to a file access in a parrallel program
```cs
using System;
using System.Threading;

internal class Program
{

    private static void Main(string[] args)
    {
       Parallel.For(0, 10, i => OneFileAtATimeProxy.AppendAllText("A.txt", i + ", "));
    }

    static class OneFileAtATimeProxy
    {
        static readonly object FileInUse = new object();

        public static void AppendAllText(string filename, string text)
        {

            lock (FileInUse)
            { 
                File.AppendAllText(filename, text); 
            }
        }
    }
}

```



## Example : Caching
```cs
using System.Collections.Generic;
using System.Threading.Tasks;
using HPlusSports.DAL;
using HPlusSports.Models;
using Microsoft.Extensions.Caching.Memory;

namespace HPlusSports.Core
{
    public class CachingOrderService : IOrderService
    {
        readonly string OrderCustomerCacheKey = "OrderSet";
        IMemoryCache _cache;
        IOrderService _orderService;

        public CachingOrderService(IOrderService orderService, IMemoryCache memoryCache){
            _orderService = orderService;
            _cache = memoryCache;
        }
        public Task<Order> CompleteOrder(NewOrderInformationBuilder builder)
        {
            _cache.Remove(OrderCustomerCacheKey);
            return _orderService.CompleteOrder(builder);
        }

        public Task<IList<Order>> GetCustomerOrders(int CustomerId)
        {
            return _orderService.GetCustomerOrders(CustomerId);
        }

        public Task<IList<Order>> GetOrdersWithCustomers()
        {
            return _cache.GetOrCreateAsync(OrderCustomerCacheKey,
                (entry) =>  _orderService.GetOrdersWithCustomers());
        }

        public NewOrderInformationBuilder StartOrder(int CustomerId, int SalesPersonId)
        {
            return _orderService.StartOrder(CustomerId, SalesPersonId);
        }
    }
}
```