`Port=82; #Server port`

`UseHttps=true; #true - enabled https, false - enabled http`

`https_key="server.key" #relative path to homeis dir`

`https_cert="server.crt" #relative path to homeis dir`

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

#log level    
`LogLevel="Info";` #possible values: Error,Info,Trace    

#config smtp server

`SmtpServer="smtp server";`    
`SmtpUserName="login"`    
`SmtpPassword="password"`    
`    
