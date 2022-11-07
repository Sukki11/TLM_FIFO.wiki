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

            `include "uvm_macros.svh"
             import uvm_pkg::*;
 
             class packet extends uvm_sequence_item;
             rand bit[2:0]a;
             rand bit[3:0]b;
             `uvm_object_utils_begin(packet)
             `uvm_field_int(a,UVM_ALL_ON)
             `uvm_field_int(b,UVM_ALL_ON)
             `uvm_object_utils_end
              function new(input string name="packet");
              super.new(name);
              endfunction
              endclass 

              class componentA extends uvm_component;
              `uvm_component_utils(componentA)
               packet p;
               uvm_blocking_put_port #(packet) port;

               function new(input string name="componentA",uvm_component parent=null);
               super.new(name,parent);
               endfunction

               virtual function void build_phase(uvm_phase phase);
               super.build_phase(phase);
               port=new("port",this);
               endfunction

               virtual task run_phase(uvm_phase phase);
               phase.raise_objection(this);
               repeat(2) begin
               p=packet::type_id::create("p");
               assert(p.randomize());
               #1 port.put(p);
               p.print ();
               `uvm_info("componentA","packet sent to componentB",UVM_MEDIUM)
               end
               phase.drop_objection(this);
               endtask
               endclass

               class componentB extends uvm_component;
               `uvm_component_utils(componentB)
                packet p;
                uvm_blocking_get_port #(packet) port1;


                function new(input string name="componentB",uvm_component  parent=null);
                super.new(name,parent);
                endfunction

                virtual function void build_phase(uvm_phase phase);
                super.build_phase(phase);
                port1=new("port1",this);
                endfunction

                virtual task run_phase(uvm_phase phase);
                phase.raise_objection(this);
                repeat(2) begin

                #4 port1.get(p);

                p.print();
                `uvm_info("componentB", "received packet from componentA", UVM_MEDIUM)
                end
                phase.drop_objection(this);
                endtask
                endclass

                class my_test extends uvm_test;
                `uvm_component_utils(my_test)
                 componentA compA;
                 componentB compB;
                 uvm_tlm_fifo #(packet) m_tlm_fifo;

                 function new(input string name="my_test",uvm_component parent=null);
                 super.new(name,parent);
                 endfunction

                 virtual function void build_phase(uvm_phase phase);
                 super.build_phase(phase);
                 compA=componentA::type_id::create("compA",this);
                 compB=componentB::type_id::create("compB",this);
                 m_tlm_fifo=new("uvm_tlm_fifo",this,2);
                 endfunction

                 virtual function void connect_phase(uvm_phase phase);
                 compA.port.connect(m_tlm_fifo.put_export);
                 compB.port1.connect(m_tlm_fifo.get_export);
                 endfunction

                 virtual task run_phase(uvm_phase phase);
                 forever
                 begin
                 if(m_tlm_fifo.is_full())
                 begin
                 #1   `uvm_info("tlm_fifo","fifo is full",UVM_MEDIUM)
                 end
                 else
                 begin
                 #1  `uvm_info("tlm_fifo","fifo is empty",UVM_MEDIUM)
                 end
                 end
                 endtask
                 endclass

                 module tb;
                 initial
                 begin
                 run_test("my_test");
                 end
                 endmodule


**Explaination:-** 
The connection between two components via a **TLM_FIFO** is done at a higher hierarchical level. Since both the components are directly instantiated within the class, the connection between them can be done during the connect_phase of the test.    

UVM TLM_FIFO in this example is defined to have a depth of 2. The **put_export** is connected to the ComponentA **put** port and the **get_export** is connected to the ComponentB **get** port.

**Output Snap:-**

![tlm1p drawio](https://user-images.githubusercontent.com/113416951/200240372-fdb220c8-d048-4346-a57f-e94b80711f36.png)

![TLM2 drawio](https://user-images.githubusercontent.com/113416951/200244606-2e7958ff-a0c2-4ecb-993d-6ef936d6866d.png)

![TLMA drawio (1)](https://user-images.githubusercontent.com/113416951/200245390-80753b1f-0685-4e53-b81d-2bee16797329.png)

![TLM drawio](https://user-images.githubusercontent.com/113416951/200245746-8a7dfc94-2ecc-4902-9f86-b85e0ffadab9.png)


**Explaination:-**

In the output it is observed fifo is becoming full at 4ns.

