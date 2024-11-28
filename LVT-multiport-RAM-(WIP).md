Представим что нам нужна хранилка с N портами чтения и N портами записи. Создаем модуль lvt_multiport_ram:

```
module lvt_multiport_ram
#(parameter MEMD = 16, // глубина памяти (количество элементов)
  parameter DATAW = 32, // ширина элемента
  parameter nRPORTS = 2, // количество портов для чтения
  parameter nWPORTS = 2) // количество портов для записи
(
 input clk,  // клок
 input [nWPORTS - 1 : 0] WEnb , // включатели записи (по одному для каждого порта)
 input [`log2(MEMD) * nWPORTS - 1 : 0] WAddr,  // адреса для записи (по одному для каждого порта)
 input [DATAW * nWPORTS - 1:0] WData,  // данные для записи (по одному элементу на адрес / порт)
 input [`log2(MEMD) * nRPORTS - 1 : 0] RAddr,  // адреса для чтения (по одному для каждого порта)
 output reg [DATAW * nRPORTS - 1 : 0] RData); // данные для чтения (по одному элементу на адрес / порт)
 endmodule
```

Создаем экземпляр:
```
lvt_multiport_ram
#(.MEMD (MEMD),
  .DATAW  (DATAW),
  .nRPORTS(nRPORTS),
  .nWPORTS(nWPORTS))
lvt_multiport_ram_i
(.clk(clk),
 .WEnb(WEnb),
 .WAddr(WAddr),
 .WData(WData),
 .RAddr(RAddr),
 .RData(RData));
```

Отрефакторил LVT от пацанов из UBC:
```
module lvt
#(
  parameter MEMD = 16,
  parameter nRPORTS = 2,
  parameter nWPORTS = 2,
  parameter RDW = 0,
  parameter IZERO = 1,
  parameter IFILE = ""
)
(
  input clk,
  input [nWPORTS - 1 : 0] WEnb,
  input [`log2(MEMD) * nWPORTS - 1 : 0] WAddr,
  input [`log2(MEMD) * nRPORTS-1 : 0] RAddr,
  output [`log2(nWPORTS) * nRPORTS-1 : 0] RBank
);

  localparam ADDRW = `log2(MEMD);
  localparam LVTW  = `log2(nWPORTS);

  reg [LVTW * nWPORTS - 1:0] WData;
  integer i;
  
  (* ramstyle = "logic" *) reg [LVTW - 1 : 0] mem [0 : MEMD - 1];
  initial begin
    if (IZERO) begin
      for (i = 0; i < MEMD; i = i + 1) begin
        mem[i] = {LVTW{1'b0}};
      end
    end

    else if (IFILE != "") begin
      $readmemh({IFILE,".hex"}, mem);
    end
  end
  
  always @* begin
    for (i = 0; i < nWPORTS; i = i + 1) begin
      WData[i * LVTW +: LVTW] = i;
    end
  end
  
  /*
  WData[0 * LVTW +: LVTW] = 0;
  WData[1 * LVTW +: LVTW] = 1;
  WData[2 * LVTW +: LVTW] = 2;
  WData[3 * LVTW +: LVTW] = 3;
  ...
  */

  always @(posedge clk) begin
    for (i = 1; i <= nWPORTS; i = i + 1)
      if (WEnb[i - 1]) begin
        if (RDW) begin
          mem[WAddr[i * ADDRW - 1 -: ADDRW]] = WData[i * LVTW - 1 -: LVTW];
        end

        else begin
          mem[WAddr[i * ADDRW - 1 -: ADDRW]] <= WData[i * LVTW - 1 -: LVTW];
        end
      end

      for (i = 1; i <= nRPORTS; i = i + 1) begin
        if (RDW) begin
          RBank[i * LVTW - 1 -: LVTW] = mem[RAddr[i * ADDRW - 1 -: ADDRW]];
        end
        else begin
          RBank[i * LVTW - 1 -: LVTW] <= mem[RAddr[i * ADDRW - 1 -: ADDRW]];
        end
      end
    end
  end
endmodule
```