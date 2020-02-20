## AXI-Stream

[Here](https://lauri.xn--vsandi-pxa.com/hdl/zynq/axi-stream.html) is some basic info about the AXI-Stream and AXI-Stream Video interfaces. We are sticking to simple AXI-S for now. 

The interface defintition can be found in Vivado language templates (Tools/Language Templates, search for "stream"). In most cases only 4 signals are needed:
<pre><code>
module myLittleModule(
  (* X_INTERFACE_INFO = "xilinx.com:interface:axis:1.0 MY_AXIS_SLAVE TDATA" *)
  input [31:0] s_tdata, 
  (* X_INTERFACE_INFO = "xilinx.com:interface:axis:1.0 MY_AXIS_SLAVE TLAST" *)
  input s_tlast, 
  (* X_INTERFACE_INFO = "xilinx.com:interface:axis:1.0 MY_AXIS_SLAVE TVALID" *)
  input s_tvalid, 
  (* X_INTERFACE_INFO = "xilinx.com:interface:axis:1.0 MY_AXIS_SLAVE TREADY" *)
  output s_tready
)
</code></pre> 

`X_INTERFACE_INFO` tells Vivado that these ports belong to the AXI-S port named `MY_AXIS_SLAVE`, so it can be easily connected to other modules in the Block Design Editor. Master ports can be defined the same way, just change the inputs to outputs and vice versa.

## AXI Direct Memory Access 
[This](https://www.youtube.com/watch?v=Yklu68WopBo) tutorial demonstrates moving data from the CPU's memory to a FIFO and back using the AXI Direct Memory Access IP core. At 20:48 the guy presents the most complicated way of importing the example project. Simply open the BSP's `system.mss` file, click `Import Examples` next to `axi_dma_0`, and choose the `simple_intr` project.
