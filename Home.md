Connections Net Core
var connection = @"Data Source=(LocalDb)\MSSQLLocalDb;Initial Catalog=LightsList;Connect Timeout=60;TrustServerCertificate=False;ApplicationIntent=ReadWrite;";
  //services.AddDbContext<LightsContext>(opt =>opt.UseInMemoryDatabase("LightsList"));
   services.AddDbContext<LightsContext>(options =>options.UseSqlServer(connection));
    //Configuration.GetConnectionString("LightsList")
   // Migrate and seed the database during startup. Must be synchronous.
    services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_2);
