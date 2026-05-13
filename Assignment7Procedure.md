Here is the complete, step-by-step process to build a Java Client-Server application in NetBeans using a standard SOAP Web Service (JAX-WS) and a Servlet-based web client.
To keep this simple and framework-free, we will rely on standard Java EE / Jakarta EE APIs.
> **Important Prerequisite:** Make sure you are using **GlassFish Server** or **Payara Server** in NetBeans. Standard Apache Tomcat does not have built-in Web Service (JAX-WS) libraries and requires manual configuration, whereas GlassFish supports this right out of the box.
> 
### Part 1: Create the Calculator Web Service
First, we will create the server-side application that handles the calculation.
**1. Create the Service Project**
 * Open NetBeans and go to **File > New Project**.
 * Select **Java Web** (or **Java with Ant/Maven > Java Web**) and choose **Web Application**. Click Next.
 * Name the project CalculatorServiceApp and click Next.
 * Ensure your Server is set to **GlassFish Server** (or Payara) and Java EE Version is **Java EE 7 or 8**. Click Finish.
**2. Create the Web Service Class**
 * Right-click your CalculatorServiceApp project in the Projects window.
 * Select **New > Web Service**. *(If you don't see it, go to New > Other > Web Services > Web Service).*
 * Name the Web Service CalculatorWS.
 * Put it in a package, for example: com.calculator.service. Click Finish.
**3. Add the "Add" Operation**
NetBeans will generate a default file. Replace the code inside CalculatorWS.java with this:
```java
package com.calculator.service;

import javax.jws.WebService;
import javax.jws.WebMethod;
import javax.jws.WebParam;

@WebService(serviceName = "CalculatorWS")
public class CalculatorWS {

    @WebMethod(operationName = "add")
    public int add(@WebParam(name = "num1") int num1, @WebParam(name = "num2") int num2) {
        return num1 + num2;
    }
}

```
**4. Deploy and Test the Service**
 * Right-click CalculatorServiceApp and select **Deploy** (or **Run**).
 * Once deployed, expand the **Web Services** folder in your project tree, right-click CalculatorWS, and select **Test Web Service**.
 * Your browser will open a testing page. You will see a WSDL URL at the top (e.g., http://localhost:8080/CalculatorServiceApp/CalculatorWS?wsdl). **Copy this WSDL URL**, as you will need it for the client.
### Part 2: Create the Client Application
Now, we will create a separate web client that features an HTML page for user input and a Servlet to communicate with the web service.
**1. Create the Client Project**
 * Go to **File > New Project > Java Web > Web Application**.
 * Name the project CalculatorClientApp and click Next.
 * Select the same GlassFish server and click Finish.
**2. Create the Web Service Client**
 * Right-click the CalculatorClientApp project.
 * Select **New > Web Service Client**. *(If you don't see it, go to New > Other > Web Services > Web Service Client).*
 * Select **WSDL URL** and paste the WSDL URL you copied earlier (e.g., http://localhost:8080/CalculatorServiceApp/CalculatorWS?wsdl).
 * Specify a package name, like com.calculator.client. Click Finish. NetBeans will automatically generate the code needed to talk to your service.
**3. Create the User Input Web Page (HTML/JSP)**
 * Expand the **Web Pages** folder in your client project and open index.html (or index.jsp).
 * Replace the <body> contents with a simple form pointing to our future servlet:
```html
<!DOCTYPE html>
<html>
    <head>
        <title>Calculator Client</title>
    </head>
    <body>
        <h2>Addition Calculator</h2>
        <form action="CalculatorServlet" method="POST">
            <label>Enter Number 1:</label>
            <input type="number" name="num1" required><br><br>
            
            <label>Enter Number 2:</label>
            <input type="number" name="num2" required><br><br>
            
            <input type="submit" value="Calculate Sum">
        </form>
    </body>
</html>

```
**4. Create the Servlet**
 * Right-click the CalculatorClientApp project and select **New > Servlet**.
 * Name the Servlet CalculatorServlet and put it in a package like com.calculator.servlet. Click Next.
 * **Important:** Make sure the check box "Add information to deployment descriptor (web.xml)" is checked (or ensure the @WebServlet annotation in the generated code matches the form action URL). Click Finish.
**5. Write the Servlet Code**
Replace the generated code inside CalculatorServlet.java with the following. This code grabs the inputs, calls the web service, and prints the result:
```java
package com.calculator.servlet;

import com.calculator.client.CalculatorWS;
import com.calculator.client.CalculatorWS_Service;
import java.io.IOException;
import java.io.PrintWriter;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.xml.ws.WebServiceRef;

@WebServlet(name = "CalculatorServlet", urlPatterns = {"/CalculatorServlet"})
public class CalculatorServlet extends HttpServlet {

    // This annotation automatically injects the web service reference
    @WebServiceRef(wsdlLocation = "WEB-INF/wsdl/localhost_8080/CalculatorServiceApp/CalculatorWS.wsdl")
    private CalculatorWS_Service service;

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        
        response.setContentType("text/html;charset=UTF-8");
        try (PrintWriter out = response.getWriter()) {
            
            // 1. Get numbers from the HTML form
            int n1 = Integer.parseInt(request.getParameter("num1"));
            int n2 = Integer.parseInt(request.getParameter("num2"));
            
            // 2. Call the Web Service
            CalculatorWS port = service.getCalculatorWSPort();
            int sum = port.add(n1, n2);
            
            // 3. Display the result
            out.println("<!DOCTYPE html>");
            out.println("<html>");
            out.println("<head><title>Result</title></head>");
            out.println("<body>");
            out.println("<h2>Calculation Result</h2>");
            out.println("<p>The sum of " + n1 + " and " + n2 + " is: <strong>" + sum + "</strong></p>");
            out.println("<a href='index.html'>Go Back</a>");
            out.println("</body>");
            out.println("</html>");
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}

```
*(Note: If NetBeans complains about the @WebServiceRef path, you can also delete that annotation and instantiate the service manually inside the doPost method by writing: CalculatorWS_Service service = new CalculatorWS_Service();)*
### Part 3: Run the Application
 1. Make sure your CalculatorServiceApp is still running.
 2. Right-click the CalculatorClientApp and select **Run**.
 3. Your browser will open to the index.html form.
 4. Enter two numbers and click **Calculate Sum**.
 5. The Servlet will intercept the POST request, transmit the numbers over SOAP to your Web Service, receive the sum, and dynamically generate an HTML response displaying the final number.
 
