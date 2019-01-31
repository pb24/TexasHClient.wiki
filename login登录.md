option (service) = "Login";  
option (cpath) = "login";  
option (spath) = "login";  
  
message CreateRole_C_1 {  
　　required int32 id=1;  
　　required string name=2;  
　　required int32 psw=3;  
}  
message CreateRole_S_1 {  
　　required int32 id=1;  
　　required string name=2;  
}  
  
message Login_C_2 {  
　　required int32 id=1;  
　　required int32 psw=2;  
}  
message Login_S_2 {  
　　required int32 id=1;  
}  
  
message TempLogin_C_3 {  
  
}  
message TempLogin_S_3 {  
  
}  