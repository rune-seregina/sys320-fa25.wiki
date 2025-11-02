* Access "access.log" under /var/log/apache2
  * use `tail -f` to view last 10 logs of files
* `cut` can help further parse logs
  * <img width="606" height="62" alt="image" src="https://github.com/user-attachments/assets/2c8d8b9b-d685-4876-a84a-390df0648f0c" />

    * `--line-buffered` option is used for real time monitoring.
    * `egrep` is grep with option –E meaning regex.
  * <img width="607" height="272" alt="image" src="https://github.com/user-attachments/assets/c35c58df-60c3-4d61-b1c7-3fdf493cac20" />
  * <img width="610" height="349" alt="image" src="https://github.com/user-attachments/assets/e80ab2e6-b84f-4008-9726-4a3d584eb95a" />
#### Bash Functions
* single line function
  * <img width="568" height="194" alt="image" src="https://github.com/user-attachments/assets/6c7a4322-0366-48c3-99a6-41554f767ea4" />
* function definition
  * <img width="545" height="270" alt="image" src="https://github.com/user-attachments/assets/58318f2a-0ecb-44d5-980c-ba00bfc7036a" />
* function parameters
  * <img width="575" height="243" alt="image" src="https://github.com/user-attachments/assets/d2f08ba6-8fd3-4980-bb04-3acccd287e9a" />
   * When a local variable is set inside the function body with the same name as an existing global variable, it will have precedence over the global variable.
  * Global variables can be changed from within the function.
* function return
  * <img width="485" height="304" alt="image" src="https://github.com/user-attachments/assets/8d3c3275-1e40-4f75-8926-e3f0be7a934e" />
  * <img width="258" height="90" alt="image" src="https://github.com/user-attachments/assets/7375c71f-ee27-48df-bdb0-03a902352942" />
  * <img width="572" height="317" alt="image" src="https://github.com/user-attachments/assets/37676413-fb36-4879-bb5f-87c868fbb49c" />
#### HTTP
* 400 Bad Request - server will not process request due to client error
* 401 Unauthorized - client is unauthenticated for the request
* 403 Forbidden - client does not have access rights to the content, server is refusing to give requested resource
* 404 Not Found - server cannot find requested resource
* 200 OK - Success 
#### ufw firewall
* <img width="595" height="269" alt="image" src="https://github.com/user-attachments/assets/23cba022-c82f-4871-894a-0b5dcd6751b9" />
* <img width="560" height="324" alt="image" src="https://github.com/user-attachments/assets/c71f79ab-b9b0-4caf-b0b5-30daf34e0548" />
* <img width="565" height="326" alt="image" src="https://github.com/user-attachments/assets/301541d0-5c0c-492f-bfcd-9187475b5aac" />
* <img width="598" height="342" alt="image" src="https://github.com/user-attachments/assets/cdd25fbd-11dc-4888-82e8-20dc37cd7704" />