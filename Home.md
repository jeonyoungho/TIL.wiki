# 웹프레임워크2(B) - Homework #3

<img width="844" alt="스크린샷 2020-06-17 오후 5 41 41" src="https://user-images.githubusercontent.com/44339530/84876096-cf38bc00-b0c1-11ea-9b2f-56d184f013f8.png">


<h3>1. Main URL: http://localhost:9090/api/v1/**</h3>
1-1)application.properties에 sever 포트 설정<br>
<img width="450" alt="스크린샷 2020-06-17 오후 5 58 21" src="https://user-images.githubusercontent.com/44339530/84877959-2344a000-b0c4-11ea-9645-c91a85fa6e0f.png">

1-2)ProductController에 URL매핑  
<img width="450" alt="스크린샷 2020-06-17 오후 5 57 54" src="https://user-images.githubusercontent.com/44339530/84877926-13c55700-b0c4-11ea-9429-87069bac3142.png">

<h3>2. API method</h3>

* Create/Add(POST): create new product  
  * POST http://localhost:9090/api/v1/products  
<img width="844" alt="스크린샷 2020-06-17 오후 6 42 52" src="https://user-images.githubusercontent.com/44339530/84882569-6b66c100-b0ca-11ea-9627-e29eee5aefae.png">  
  
* Retrieve/Get (GET):
  * Get full list of products: http://localhost:9090/api/v1/products  
<img width="844" alt="스크린샷 2020-06-17 오후 6 10 57" src="https://user-images.githubusercontent.com/44339530/84879231-e5e11200-b0c5-11ea-9924-fa20eec6fafc.png"><br>
  * Get details of products with id=N: http://localhost:8080/api/v1/products/{id} 
<img width="844" alt="스크린샷 2020-06-17 오후 6 16 13" src="https://user-images.githubusercontent.com/44339530/84879792-a23ad800-b0c6-11ea-830d-80bf8e3bdf73.png"><br>
  * Fetch all products of a category: http://localhost:9090/api/v1/products/category/{category}  
<img width="844" alt="스크린샷 2020-06-17 오후 6 40 25" src="https://user-images.githubusercontent.com/44339530/84882319-03b07600-b0ca-11ea-8511-49f42ad18ac1.png"><br>

* Update (PUT): modify values of product with id=N: PUT http://localhost:9090/api/v1/products/{id}  
<img width="844" alt="스크린샷 2020-06-17 오후 6 45 13" src="https://user-images.githubusercontent.com/44339530/84882758-af59c600-b0ca-11ea-8fa7-6957f9fb9a53.png">  

* Delete (DELETE): delete product with id=N: DELETE http://localhost:9090/api/v1/products/{id}  
<img width="844" alt="스크린샷 2020-06-17 오후 6 46 44" src="https://user-images.githubusercontent.com/44339530/84882984-f9db4280-b0ca-11ea-84ce-a9ab523a9dd2.png">  


<h3>3. Spring Boot의 actuator를 활용하여 Products REST API에 대한 URL Mapping 정보를 캡 쳐해서 보여라.</h3>
<img width="844" height="600" alt="스크린샷 2020-06-17 오후 6 48 35" src="https://user-images.githubusercontent.com/44339530/84883141-28f1b400-b0cb-11ea-825a-a082ff0bc636.png">  
<img width="844" height="600" alt="스크린샷 2020-06-17 오후 6 49 03" src="https://user-images.githubusercontent.com/44339530/84883196-39099380-b0cb-11ea-9483-f5bdf34d9a04.png">  
<img width="844" height="600" alt="스크린샷 2020-06-17 오후 6 49 29" src="https://user-images.githubusercontent.com/44339530/84883254-47f04600-b0cb-11ea-8a69-600040aa2566.png">  
<img width="844" height="600" alt="스크린샷 2020-06-17 오후 6 49 50" src="https://user-images.githubusercontent.com/44339530/84883307-550d3500-b0cb-11ea-93cf-447672362de8.png">  
<img width="844" height="600" alt="스크린샷 2020-06-17 오후 6 50 07" src="https://user-images.githubusercontent.com/44339530/84883354-5e969d00-b0cb-11ea-8fdc-cb68768da8c1.png">  
<img width="844" height="600" alt="스크린샷 2020-06-17 오후 6 50 34" src="https://user-images.githubusercontent.com/44339530/84883402-6e15e600-b0cb-11ea-8d4b-673177861c5f.png">  
<img width="844" height="600" alt="스크린샷 2020-06-17 오후 6 50 50" src="https://user-images.githubusercontent.com/44339530/84883429-7837e480-b0cb-11ea-94b9-99631511d49c.png">  
<img width="844" height="600" alt="스크린샷 2020-06-17 오후 6 51 09" src="https://user-images.githubusercontent.com/44339530/84883473-838b1000-b0cb-11ea-8957-5d768737067f.png">  
<img width="844" height="250" alt="스크린샷 2020-06-17 오후 6 51 32" src="https://user-images.githubusercontent.com/44339530/84883522-91409580-b0cb-11ea-82fb-c6385a4818e1.png">  

