**Session 12 Notes**

JEE:
	Java Enterprise Edition:
	We will develop Web Apps for solving problems for Enterprises
		1. Servlet
		2. JSP

	Technologies:
		Hibernate
		Spring
		.
		..
		....	

	Use Case
		
		User Registration
		-----------------
			Business Logic -> Controller
			JDBC
			insert into User values(......)

		User Login	
		----------
			Business Logic -> Controller
			JDBC
			select * from User where email = ? and password = ?


		Servlet -> Java Program which runs on Server
		If we wish to code on server we need to use Servlet !!



		interface Servlet{
			void init();
			void service();
			voide destroy();
		}

		class GenericServlet implements Servlet{
			public void init(){

			}
			public void service(){

			}
			public voide destroy(){

			}
		}

		class HttpServlet extends GenericServlet{
			public void init(){

			}
			public void service(){ // Handle any type i.e. get or post from Client

			}
			public voide destroy(){

			}
			public void doGet(){ // Handle Get Request from Client

			}

			public void doPost(){ // Handle Post Request from Client

			}
			//...
			//..
		}

		class MyServlet extends HttpServlet{
			
			public void init(){

			}
			public void service(){ // Handle any type i.e. get or post from Client

			}
			public voide destroy(){

			}
		}

		class YourServlet extends HttpServlet{

			public void doPost(){ // Handle Post Request from Client

			}

		}





		


