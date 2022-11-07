Welcome to the TLM_FIFO

# **TLM FIFO**

When two Components are working as Initiators, the FIFO is used as storage device which stores the data temporarily.    
Let us consider ComponentA and ComponentB as two Components. Now the ComponentA may generate multiple transactions while the ComponentB is still working on single transaction. In this scenario FIFO is used to store data temporarily without any loss in the data.  

The transactions given by the ComponentA are temporarily store in **TLM-FIFO** and given one by one to ComponentB.


**FLOWCHART:-**

![image](https://user-images.githubusercontent.com/113416951/200227981-5b3e6bf3-49e7-458b-8fe6-a67da7910a5e.png)

Both the ports in Component A and Component B are connected to the exports in TLM_FIFO.

As explained above Component A , Component B both acts as initiators. ComponentA, ComponentB has Port where port initiates the transaction. The FIFO has export pins where it responds to the request of the port.
    

**CODE:-*






**Explaination:-** 
The connection between two components via a **TLM_FIFO** is done at a higher hierarchical level. Since both the components are directly instantiated within the class, the connection between them can be done during the connect_phase of the test.    

UVM TLM_FIFO in this example is defined to have a depth of 2. The **put_export** is connected to the ComponentA **put** port and the **get_export** is connected to the ComponentB **get** port.

