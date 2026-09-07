--- Monday 7 September ---

13 Aug:             Changed how bookings are accessed, created and cancelled from providing userid to getting userid from httpcontext; Changed only admin can access to user; Updated integration tests and/or unit tests accordingly; Continue building integration tests for endpoints of BookingController.

Today:             Migrate to MTP.

Blockers:  

--- Thursday 13 August ---

Tuesday:           Building integration tests for endpoints of BookingController.

Today:             Changed how bookings are accessed, created and cancelled from providing userid to getting userid from httpcontext; Changed only admin can access to user; Updated integration tests and/or unit tests accordingly; Continue building integration tests for endpoints of BookingController.

Blockers:  

--- Tuesday 11 August ---

Yesterday:         Completed integration tests for all endpoints of RoomController.

Today:             Building integration tests for endpoints of BookingController; changed the way to generate sample data from generate once for the whole test class to reset database each test (to avoid results of one test affecting other tests); changed how to create bookingcontroller in BookingControllerUnitTests from Dependency injection in constructor to create the controller in each test to mimic getting user id and username from httpcontext. 

Blockers:  

--- Monday 10 August ---

Last Friday:       Building integration tests for endpoints of RoomController.

Today:             Completed integration tests for all endpoints of RoomController.

Blockers:  

--- Friday 7 August ---

Yesterday:         Completed integration tests for all endpoints of UserController

Today:             Building integration tests for endpoints of RoomController.

Blockers:  	   -

--- Thursday 6 August ---

Yesterday:         Completed integration tests for all endpoints of AuthController

Today:             Completed integration tests for all endpoints of UserController

Blockers:  	   -

--- Wednesday 5 August ---

Yesterday:         Tested refresh token flow and building integration tests for testing create user flow

Today:             Completed integration test of all endpoints of AuthController

Blockers:  	   -

--- Tuesday 4 August ---

Yesterday:         Built integration test for testing refresh token flow

Today:             Tested refresh token flow and building integration tests for testing create user flow

Blockers:  	   -

--- Monday 3 August ---

Last Friday:       Tested login flow.

Today:             Built integration test for testing refresh token flow

Blockers:  	   -

--- Friday 31 July ---

Yesterday:         Building integration test.

Today:             Tested login flow.

Blockers:  	   -

--- Thursday 30 July ---

Yesterday:         Completed the unit tests of Authentication and Authorization.

Today:             Building integration test.

Blockers:  	   -

--- Wednesday 29 July ---

Yesterday:         Solved the database connection issue.

Today:             Completed the unit tests of Authentication and Authorization.

Blockers:  	   -

--- Tuesday 28 July ---

Yesterday:         Modified controllers to check the input parameter by checking if ModelState is valid; Corrected the mistakes on logic when I split service into service and repository; Corrected the mistakes on initializing ClientCacheRepository

Today:             Solved the database connection issue.

Blockers:  	   -

--- Monday 27 July ---

Last Tuesday:      Implemented unit tests for the authentication parts of UserService.

Today:             Modified controllers to check the input parameter by checking if ModelState is valid; Corrected the mistakes on logic when I split service into service and repository; Corrected the mistakes on initializing ClientCacheRepository

Blockers:  	   unable to connect to the database

--- Tuesday 21 July ---

Last Tuesday:      Developed authorization and authentication.

Today:             Implemented unit tests for the authentication parts of UserService.
 
Blockers:  	   --

--- Tuesday 14 July ---

Yesterday:         Studied how to secure web api, e.g. HMAC authentication, basic authentication, role-based basic authentication, JWT authentication, etc... Implementing authentication and authorization by referencing example in Dotnettutorials.com.

Today:             Developed authorization and authentication.

Blockers:  	   --

--- Monday 13 July ---

Friday:            Completed storing password securely, list of booking by username and the related unit tests.

Today:             Studied how to secure web api, e.g. HMAC authentication, basic authentication, role-based basic authentication, JWT authentication, etc... Implementing authentication and authorization by referencing example in Dotnettutorials.com.

Blockers:  	   --

--- Friday 10 July ---

Yesterday:         Completed cancel booking feature and unit tests.

Today:             Completed storing password securely, list of booking by username and the related unit tests.

Blockers:  	   --

--- Thursday 9 July ---

Yesterday:         Completed all unit tests for BookingService and BookingRepo

Today:             Completed cancel booking feature and unit tests.

Blockers:  	   --

--- Wednesday 8 July ---

Yesterday:         Completed ListBookings unit tests for BookingService; Writing BookRoom unit tests for BookingService

Today:             Completed all unit tests for BookingService and BookingRepo

Blockers:  	   --

--- Tuesday 7 July ---

Yesterday:        Completed unit tests for BookingController and MapBooking2DTO, IsStatusValid, StatusMappingEnum2String, StatusMappingString2Enum unit tests for BookingService.

Today:            Completed ListBookings unit tests for BookingService; Writing BookRoom unit tests for BookingService
 
Blockers:  	   --

--- Monday 6 July ---

Last Friday:       Completed ListBookings unit tests for BookingController; Writing BookRoom unit tests for BookingController.

Today:             Completed unit tests for BookingController and MapBooking2DTO, IsStatusValid, StatusMappingEnum2String, StatusMappingString2Enum unit tests for BookingService.

Blockers:  	   --

--- Friday 3 July ---

Yesterday:         Completed FindAvailableRooms unit tests; Completed BookRoom, IsRoomAvailable and ListBookings methods.

Today:             Completed ListBookings unit tests for BookingController; Writing BookRoom unit tests for BookingController.

Blockers:  	   --

--- Thursday 2 July ---

Yesterday:         Tested FindAvailableRooms method; Completed FindAvailableRooms unit tests for RoomController; Wrtiing FindAvailableRooms unit tests for RoomService

Today:             Completed FindAvailableRooms unit tests; Completed BookRoom, IsRoomAvailable and ListBookings methods.

Blockers:  	   --

--- Wednesday 1 July ---

Yesterday:         Tested FindAvailableRooms method; Completed FindAvailableRooms unit tests for RoomController; Wrtiing FindAvailableRooms unit tests for RoomService

Today:             Completed FindAvailableRooms unit tests and TimeServices class.

Blockers:  	   --

--- Tuesday 30 June ---

Yesterday:         Seeded Bookings; Added FindAvailableRooms method.

Today:             Tested FindAvailableRooms method; Completed FindAvailableRooms unit tests for RoomController; Wrtiing FindAvailableRooms unit tests for RoomService

Blockers:  	   --

--- Monday 29 June ---

Friday:            Added List rooms function and related unit tests; Resolved all warnings

Today:             Seeded Bookings; Added FindAvailableRooms method.

Blockers:  	   --

--- Friday 26 June ---

Yesterday:         Completed unit tests for RoomService and RoomRepository.

Today:             Added List rooms function and related unit tests; Resolved all warnings

Blockers:  	   --

--- Thursday 25 June ---

Yesterday:         Completed unit tests for RoomController; building unit tests for RoomService.

Today:             Completed unit tests for RoomService and RoomRepository.

Blockers:  	   --

--- Wednesday 24 June ---

Yesterday:         Created RoomRepository, RoomService and RoomController; Fixed Build issue,
                   /usr/share/dotnet/sdk/10.0.301/NuGet.targets(521,5): error MSB3202: The project file
                   "/home/runner/work/AIBookingSystem/AIBookingSystem/WebAPI.Tests/WebAPI.Tests.csproj" was not found. 
                   [/home/runner/work/AIBookingSystem/AIBookingSystem/AIBookingSystem.slnx]

Today:             Completed unit tests for RoomController; building unit tests for RoomService;

Blockers:  	   --

--- Tuesday 23 June ---

Yesterday:         Completed unit tests for UserController and UserRespository.

Today:             Created RoomRepository, RoomService and RoomController; Fixed Build issue,
                   /usr/share/dotnet/sdk/10.0.301/NuGet.targets(521,5): error MSB3202: The project file
                   "/home/runner/work/AIBookingSystem/AIBookingSystem/WebAPI.Tests/WebAPI.Tests.csproj" was not found. 
                   [/home/runner/work/AIBookingSystem/AIBookingSystem/AIBookingSystem.slnx]

Blockers:  	   --

--- Monday 22 June ---

Saturday:          Writing unit tests for UserController

Today:             Completed unit tests for UserController and UserRespository.

Blockers:  	   --

--- Saturday 20 June ---

Yesterday:         Completed unit tests for UserService

Today:             Writing unit tests for UserController

Blockers:  	   --

--- Friday 19 June ---

Yesterday:         Continued the revamp of the project: from string to enum for role, user status, booking status; removed logs.

Today:             Completed unit tests for UserService

Blockers:  	   --

--- Thursday 18 June ---

Yesterday:         Revamped the project and split controller into two to separate service.

Today:             Continued the revamp of the project: from string to enum for role, user status, booking status; removed logs.

Blockers:  	   --

--- Wednesday 17 June ---

Yesterday:         Tested DataSeeder; Separating Controller and Service

Today:             Revamped the project and split controller into two to separate service.

Blockers:  	   --

--- Tuesday 16 June ---

Yesterday:         Built DataSeeder, but not tested yet

Today:             Tested DataSeeder; Separating Controller and Service

Blockers:  	   --

--- Monday 15 June ---

Saturday:          Implemented add user function with input validation and change log added.

Today:             Built DataSeeder, but not tested yet

Blockers:  	   pgAdmin doesn't work as expected. Although I'm able to count no. of records in the table, I'm not able to see the content of the tables.

--- Saturday 13 June ---

Yesterday:      Created UserController and UserDTO; Implemented get list of users and get user endpoints.

Today:          Implemented add user function with input validation and change log added.

Blockers:  	-

--- Friday 12 June ---

Yesterday:      Reset postgres superuser password; Created dBContext class; Applied database migrations => database tables are ready

Today:          Created UserController and UserDTO; Implemented get list of users and get user endpoints.

Blockers:  	-

--- Thursday 11 June ---

Yesterday:     	Learned EF core framework; Updated Models and the initial setup of the project in Readme

Today:          Reset postgres superuser password; Created dBContext class; Applied database migrations => database tables are ready

Blockers:  	-

--- Wednesday 10 June ---

Yesterday:     	Learned "Create a controller-based web API with ASP.NET Core", Dependency Injection (DI), "Routing to controller actions in ASP.NET Core"; Documented the API design; Created Models

Today:     	Learned EF core framework; Updated Models and the initial setup of the project in Readme

Blockers:  	-

--- Tuesday 9 June ---

Yesterday:     	Initialized the project; Understanding controller-based WebApi app

Today:     	Learned "Create a controller-based web API with ASP.NET Core", Dependency Injection (DI), "Routing to controller actions in ASP.NET Core"; Documented the API design; Created Models

Blockers:  	-

--- Monday 8 June ---

Saturday:     	Added user story - user login in project board; Added stories points to each user story; Updated Data Model to add access log table; Updated iteration name and assigned them to user stories; Removed Requirements from Wiki to avoid duplication; Learned Git commands; Made Acceptance criteria to become tasks.

Today:     	Initialized the project; Understanding controller-based WebApi app

Blockers:  	-

--- Saturday 6 June ---

Yesterday:     	Created System diagram and Data model; Updated Risk register; Created CI workflow in GitHub; Added User stories in issues on GitHub.

Today:     	Added user story - user login in project board; Added stories points to each user story; Updated Data Model to add access log table; Updated iteration name and assigned them to user stories; Removed Requirements from Wiki to avoid duplication; Learned Git commands; Made Acceptance criteria to become tasks.

Blockers:  	-

--- Friday 5 June ---

Yesterday:     	Updated the project charter based on the PM guide; read the Scrum Guide and understood more about this; Created user stories and the corresponding criteria.

Today:     	Created System diagram and Data model; Updated Risk register; Created CI workflow in GitHub; Added User stories in issues on GitHub.

Blockers:  	-

--- Thursday 4 June ---

Yesterday: 	Simplified the scope of the project.

Today:     	Updated the project charter based on the PM guide; read the Scrum Guide and understood more about this; Created user stories and the corresponding criteria.

Blockers:  	-

--- Wednesday 3 June ---

Yesterday: 	Create GitHub repository for the AI room booking system; Learn and Formulate project charter.

Today:     	Simplified the scope of the project.

Blockers:  	Fine tuning the project roadmap.

--- Tuesday 2 June ---

Yesterday: 	Watch Microsoft Learn C# for beginners videos(Part 4- 10).

Today:     	Create GitHub repository for the AI room booking system; Learn and Formulate project charter.

Blockers:  	Something wrong with the project roadmap generated by AI.