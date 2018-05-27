`Port=82; #Server port`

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
