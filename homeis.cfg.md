`Port=82; #Server port`

`UseHttps=true;`

`#true - enabled https, false - enabled http`

`#relative path to homeis dir`

`https_key="server.key"`

`https_cert="server.crt"`

`    SerialPorts = (         {`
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