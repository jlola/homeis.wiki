`Port=82; #Server port`

`UseHttps=true; #true - enabled https, false - enabled http`

`SerialPorts = (         {`
                `Port="/dev/ttyUSB0"             #name of port`
                `Driver="Modbus"                 #driver: Modbus over tty`
                `Name="modbus"`
                `},`
                `{`
                `Port="SimulatedPort"            #name of port`
                `Driver="ModbusSimulator"        #driver: Simulator of module`
                `Name="Simulator"`
                `}`
`);`