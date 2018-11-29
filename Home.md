Welcome to the Errorlogging.Mongodb wiki!
You can use Following  enum to define error 
 enum ErrorType
    {
        Informal = 1,
        Critical = 2,
        Normal = 3,
        ToIgnore = 4,
    } 

 MongoDbErrorLog.Logging logging = new Logging(new MongoDbErrorLog.Resources.LogSettings("Server IP", "Server Address", Port));




logging.Save(string applicationName, ErrorType errorType[MongoDbErrorLog.Resources.ErrorType.Critical], DateTime time)
logging.Save(string applicationName, ErrorType errorType, DateTime time, string stackInformation)
logging.Save(string applicationName, ErrorType errorType, DateTime time, string stackInformation, string functionName)
logging.Save(string applicationName, ErrorType errorType, DateTime time, string stackInformation, string functionName, string className)
logging.Save(string applicationName, ErrorType errorType, DateTime time, string stackInformation, string functionName, string className, int lineNumber)
logging.Save(string applicationName, ErrorType errorType, DateTime time, string stackInformation, string functionName, string className, int lineNumber, string userId)