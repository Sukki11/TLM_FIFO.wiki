Welcome to the TLM_FIFO

# **TLM FIFO**

When two components are working as Initiators, the FIFO is used as storage device which stores the data temporarily.    
Let us consider component1 and component2 as two components. Now the component1 may generate multiple transactions while the component2 is still working on single transaction. In this scenario FIFO is used to store data temporarily without any loss in the data.  

The transactions given by the component1 are temporarily store in **TLM-FIFO** and given one by one to component2.