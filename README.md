# TRAFFIC-LIGHT-CONTROLLER-FSM
Traffic congestion causes accidents and delays in cities. This project designs a Verilog HDL-based traffic light controller for a T-shaped road, tested on Xilinx 14.5. Unlike fixed systems, it adjusts delays based on traffic density. Using FPGA for speed, I/O, and reconfigurability, the TLC is efficient, cost-effective, and modeled as an FSM.

INTRODUCTION:

Traffic control is one of the major challenges faced in modern cities due to the rapid growth in the number of vehicles and the highly dynamic nature of road traffic. Inefficient traffic management not only leads to long waiting times but also results in accidents, fuel wastage, and loss of valuable time. To overcome these issues, our project focuses on designing a traffic light controller (TLC) that reduces unnecessary waiting time at intersections by using Verilog HDL-based hardware design.

Verilog is a Hardware Description Language (HDL) that provides an efficient way to design and simulate digital circuits. Unlike traditional methods of manually wiring components on breadboards or printed circuit boards (PCB), which are time-consuming and error-prone, Verilog allows us to describe hardware behavior in code form. This makes the process of designing, simulating, and debugging circuits much faster and more reliable. HDL is widely used to model sequential circuits such as shift registers, as well as combinational logic circuits like adders and subtractors. It is also used in larger digital systems such as microprocessors and memory modules, offering flexibility and independence from manual hardware design.

In this project, we designed and implemented a traffic light controller for a T-shaped road, and the system was tested using Xilinx 14.5. A traffic light system is an electronic signaling device that manages the right of way at intersections by displaying red, yellow, and green signals. However, traditional traffic light systems generally operate on fixed timing delays and cannot adapt to varying traffic conditions. This often leads to two major problems: vehicles are forced to wait even when there is no traffic on the other side, and heavy traffic jams are not managed efficiently.

Our approach addresses these problems by proposing a system that evaluates traffic density and adjusts signal delays automatically, thereby reducing unnecessary waiting time and minimizing human intervention. TLCs can be implemented using microcontrollers, FPGA, or ASICs. While ASIC designs are expensive and microcontrollers have limitations in speed and I/O handling, FPGA stands out as the most suitable choice due to its high performance, reconfigurability, and cost-effectiveness. Moreover, FPGA-based TLCs can be modeled as Finite State Machines (FSM), making them highly efficient and practical for real-time traffic management applications.

PROBLEM: 

Green light indicates that there is no traffic and there is easy flow of vehicles in that route/direction.
Red light indicates that there is a traffic jam and that route is blocked for the vehicles to move and,
Yellow light indicates that the route has medium flow of vehicles.
Time delays for changing from one state to another is considered as, TMG(from S1 to S2), TY(from S2 to S3), TTG(from S3 to S4), TY(from S4 to S5), TSG(from S5 to S6) and TY(from S6 to S1) and the cycle continues.


<img width="1045" height="471" alt="image" src="https://github.com/user-attachments/assets/a0e840e7-7f7c-47e1-b853-b481e34fa655" />


STATE DIAGRAM:

<img width="810" height="467" alt="image" src="https://github.com/user-attachments/assets/a34583cf-c734-4cef-87c7-17edc08d8128" />

In Figure, The time delays are considered as follows :

TMG = 7 seconds
TY = 2 seconds
TTG = 5 seconds
TSG = 3 seconds
Until TMG seconds, the signal will remain in S1 state, and after TMG seconds, it will move to S2 state. Until TY seconds it will remain in S2 state and after TY seconds, it will move to S3 state, and so on. After TY seconds, in state S6, it will go back to S1 state and the cycle continues.


STATE TABLE:

<img width="753" height="697" alt="image" src="https://github.com/user-attachments/assets/a911ffc8-2435-4865-9a65-8ae98d1cbd0b" />

In Figure,

R = RED,
Y = YELLOW and,
G = GREEN.
ST = State Transition; A, B and C are considered as the present state. The state table is made, considering the Logic diagram/problem statement given in Figure.


RTL CODE:


  `timescale 1ns / 1ps
     module Traffic_Light_Controller(
      input clk,rst,
      output reg [2:0]light_M1,
      output reg [2:0]light_S,
      output reg [2:0]light_MT,
      output reg [2:0]light_M2 
	   );
	 
    parameter  S1=0, S2=1, S3 =2, S4=3, S5=4,S6=5;
    reg [3:0]count;
    reg[2:0] ps;
    parameter  sec7=7,sec5=5,sec2=2,sec3=3;
	 
    always@(posedge clk or posedge rst)
        begin
        if(rst==1)
        begin
        ps<=S1;
        count<=0;
        end
        else 
            case(ps)
                S1: if(count<sec7)
                        begin
                        ps<=S1;
                        count<=count+1;
                        end
                    else
                        begin
                        ps<=S2;
                        count<=0;
                        end
                S2: if(count<sec2)
                        begin
                        ps<=S2;
                        count<=count+1;
                        end
                    else
                        begin
                        ps<=S3;
                        count<=0;
                        end
              S3: if(count<sec5)
                        begin
                        ps<=S3;
                        count<=count+1;
                        end
                    else
                        begin
                        ps<=S4;
                        count<=0;
                        end
                S4:if(count<sec2)
                        begin
                        ps<=S4;
                        count<=count+1;
                        end
                    else
                        begin
                        ps<=S5;
                        count<=0;
                        end
                S5:if(count<sec3)
                        begin
                        ps<=S5;
                        count<=count+1;
                        end
                    else
                        begin
                        ps<=S6;
                        count<=0;
                        end
                S6:if(count<sec2)
                        begin
                        ps<=S6;
                        count<=count+1;
                        end
                    else
                        begin
                        ps<=S1;
                        count<=0;
                        end
                default: ps<=S1;
                endcase
            end   

            always@(ps)    
            begin   
           case(ps)          
                    S1:
                    begin
                       light_M1<=3'b001;
                       light_M2<=3'b001;
                       light_MT<=3'b100;
                       light_S<=3'b100;
                    end
                    S2:
                    begin 
                       light_M1<=3'b001;
                       light_M2<=3'b010;
                       light_MT<=3'b100;
                       light_S<=3'b100;
                    end
                    S3:
                    begin
                       light_M1<=3'b001;
                       light_M2<=3'b100;
                       light_MT<=3'b001;
                       light_S<=3'b100;
                    end
                    S4:
                    begin
                       light_M1<=3'b010;
                       light_M2<=3'b100;
                       light_MT<=3'b010;
                       light_S<=3'b100;
                    end
                    S5:
                    begin
                       light_M1<=3'b100;
                       light_M2<=3'b100;
                       light_MT<=3'b100;
                       light_S<=3'b001;
                    end
                    S6:
                    begin 
                       light_M1<=3'b100;
                       light_M2<=3'b100;
                       light_MT<=3'b100;
                       light_S<=3'b010;
                    end
  default:
                    begin 
                       light_M1<=3'b000;
                       light_M2<=3'b000;
                       light_MT<=3'b000;
                       light_S<=3'b000;
                    end
                  endcase
            end                         
endmodule

SCHEMATIC VIEW:

<img width="1280" height="587" alt="image" src="https://github.com/user-attachments/assets/3078df31-5cbd-4b8c-a9ce-3f7563f5ed84" />


TEST BENCH CODE:

`timescale 1ns / 1ps
module Traffic_Light_Controller_TB;
reg clk,rst;
wire [2:0]light_M1;
wire [2:0]light_S;
wire [2:0]light_MT;
wire [2:0]light_M2;
wire [3:0] count;
wire [2:0]ps;
Traffic_Light_Controller dut(.clk(clk) , .rst(rst) , .light_M1(light_M1) , .light_S(light_S)  ,.light_M2(light_M2),.light_MT(light_MT)  );
initial
begin
    clk=1'b0;
    forever #(1000000000/2) clk=~clk;
end

initial
begin
    rst=0;
    #1000000000;
    rst=1;
    #1000000000;
    rst=0;
    #(1000000000*200);
    $finish;
end
endmodule

OUTPUT WAVEFORMS:

<img width="1280" height="504" alt="image" src="https://github.com/user-attachments/assets/38ad19b0-8920-424f-8ab5-05e851f6eddf" />

<img width="1280" height="644" alt="image" src="https://github.com/user-attachments/assets/91d4405e-0224-4496-8e05-2664eb8ac7cf" />

<img width="1280" height="500" alt="image" src="https://github.com/user-attachments/assets/f98b4423-e9c3-4e07-add8-919d23234dce" />








