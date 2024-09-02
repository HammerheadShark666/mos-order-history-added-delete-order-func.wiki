### Azure Function - Delete Order (**mos-order-history-added-delete-order-func**)

The **mos-order-history-added-delete-order-func** is a service bus triggered Azure function.  

When an order history record has been created, the order id is placed onto the Service Bus (**sbns-microservices-order-system**) queue  (**sbq-order-history-added**). The **mos-order-history-added-delete-order-func** picks up the message from the queue and deletes the order from the database 
  
&nbsp;  
 
![Delete Order](https://github.com/user-attachments/assets/f4f1c840-6762-43ce-b363-92533fb7038b) 

The Add Order History function is based on .NET 8 and uses the MediatR design pattern.

The Github repository is integrated with Azure to provide continuous integration and continuous deployment (CI/CD) to an Azure Function.

The workflow that carries out the CI/CD also executes unit tests on the deployed function.

### Code

The code for **mos-order-history-added-delete-order-func** can be found at [code](https://github.com/HammerheadShark666/mos-order-history-added-delete-order-func)
