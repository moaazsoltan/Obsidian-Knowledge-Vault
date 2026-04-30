---
tags:
aliases:
created: 2026-01-01 16:19:08
modified: 2026-02-22 16:31:37
visit-later: true
parent:
uid:
---
Name: Factory Method, Virtual Consutrctor
Descrption: Constructor objects dynamically from another type, returning an object of expected interface
Goal: Encapsualted the returned type the separate teh cosntructiond etails from the dependent types.

![[Obsidian_Management/attachments/Pasted image 20260207224810.png|750]]

## Benefits
- Decouple the consumer from the product
- Use details from the current state or user input to create the product
- Subclassed objects can be created
- Enable dependency injection

## implementation methods
- Concrete vs. abstract creator class
- Parameterized factory methods
- Generic types for the factory method

## Summary

> Similar to the creator but instead of being assigned to an actual class its assigned to a Pure Fabrication Object. Factories are often a singleton pattern. They should include all the complex creation logic of objects.

- Separate the responsibility of complex creation into cohesive helper objects.
- Hide potentially complex creation logic from the client (domain) object.
- Allow introduction of performance-enhancing memory management strategies, such as object caching or recycling.
> [!important]
> If you wish to implement meyer's singleton it has to be done i the concrete class based on the interface of an abstract factory.


## Example Code
```cs
using System;

namespace Factory
{
    class Program
    {
        static void Main(string[] args)
        {
            var notificationServiceProvider = new NotificationServiceProvider();
            var shippingService = new ShippingService(notificationServiceProvider);
            shippingService.ShipItem();
        }
    }
    interface IUserNotifier
    {
        void NotifyUser(int id);
    }

    class EmailUserNotifier : IUserNotifier
    {
        public void NotifyUser(int id)
        {
            Console.WriteLine($"Notified User {id} By Email");
        }
    }

    class TestUserNotifier : IUserNotifier
    {
        public void NotifyUser(int id)
        {
            Console.WriteLine($"Pretending to notify User {id}");
        }
    }

    class NotificationServiceProvider
    {
        public IUserNotifier GetUserNotifier()
        {
#if DEBUG
            return new TestUserNotifier();
#else
            return new EmailUserNotifier();
#endif
        }
    }

    class ShippingService
    {
        NotificationServiceProvider _serviceProvider;
        public ShippingService(NotificationServiceProvider serviceProvider)
        {
            _serviceProvider = serviceProvider;
        }

        public void ShipItem(){
            //code to ship the item
            _serviceProvider.GetUserNotifier().NotifyUser(1);
        }
    }
}

```