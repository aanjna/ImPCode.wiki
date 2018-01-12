spring:
  profiles:
    active: development
    include: common

---

spring:
  jpa:
    hibernate:
      ddlAuto: update
    show-sql: false



logging.file: ./logs/rpa.log

spring.profiles: common

server.port: 8088
#server.port: 80
ldap.url: ldap://gc.edelcap.com:389
upload.location: D://FILES
basePackage: com.edelweiss.rpa


# PHASE2 - SOURCES (need to import by distinguish file name for csv)

accountMasterPath: D://RPA//BankAccount.csv

sftp_host: "10.250.6.15"
sftp_user: "perfiossspl"
sftp_password: "Pfs@951951"
download_location: //home//process//Download//
backup_location: //home//process//Extracted//
#download_location: D://Download//
#backup_location: D://Extracted//

datasource:
  primary:
    url: jdbc:postgresql://localhost:5432/DataBAseName	
    driverClassName: org.postgresql.Driver
    username: postgres
    password: postgres
---
spring.profiles: development

---
spring.profiles: test

---
spring.profiles: production

