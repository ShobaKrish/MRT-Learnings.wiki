

From: Sekhar, Srinivaasan <Srinivaasan.Sekhar@Chubb.com> 
Sent: Thursday, July 11, 2019 5:24 PM
To: Sekhar, Srinivaasan (Cognizant) <Srinivaasan.Sekhar@cognizant.com>
Subject: Get Report Data

[External]
USE [MRT_APP_TEST]
GO
/****** Object:  StoredProcedure [dbo].[USP_GetReportDataByReportID]    Script Date: 07/11/2019 07:52:31 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
ALTER  PROCEDURE [dbo].[USP_GetReportDataByReportID]                 
(                  
 @ReportID INT,                
 @PageIndex INT =NULL                
)          
AS  
--DROP TABLE #temp1  
--DECLARE   
--@ReportID INT,                
--@PageIndex INT =NULL   
  
--SET @ReportID = 488            
--SET @PageIndex = 0  
  
  
BEGIN                  
 DECLARE @ReportDataType VARCHAR(10)              
 DECLARE @LayoutType VARCHAR(10)                
 DECLARE @tmpProductID INT =NULL                
 DECLARE @tmpCountryCode CHAR(3)=NULL                
 DECLARE @tmpQuestionID INT=NULL                
 DECLARE @tmpTotalCount INT=NULL                
 Declare @TodayDate Date                  
 Declare @VersionDate Date                  
 Set @TodayDate =  (CONVERT(VarChar(10),GETDATE(),101))            
 Declare @ContactID UniqueIdentifier = Null                  
  Declare @UserType VARCHAR(20)    
  Declare @IsExternal VARCHAR(20)     
    
  Declare @DisplayModifiedDate BIT   
  Declare @ModifiedDate DateTime        
  
-- Get Report details                
 SELECT [ID], [ReportName],[ContactID]                
 ,[SharedBy] ,[LastRunDate],[DisplayModifiedDate]                
 ,[ReportDataType],[VersionDate],[LayoutType]                
 ,[InsertDate],[ModifiedDate],[Status]                
 FROM [UserReports]                
 WHERE ID = @ReportID             
  
 --Added by Cognizant for Defect #339 --Start Change            
 select @ContactID = ContactID FROM [UserReports]  WHERE ID = @ReportID     
 select  @IsExternal = IsExternal   FROM [UserReports]  WHERE ID = @ReportID   
 select  @DisplayModifiedDate = DisplayModifiedDate   FROM [UserReports]  WHERE ID = @ReportID   
 select  @ModifiedDate = ModifiedDate   FROM [UserReports]  WHERE ID = @ReportID   
    
 --Modified By Cognizant for #406 -- Start  
 if (@IsExternal is Not NULL)  
 BEGIN  
 Set @UserType= @IsExternal  
 END    
  --Modified By Cognizant for #406 -- End  
 ELSE  
 BEGIN  
  IF (@ContactID IS NOT NULL)              
  BEGIN              
  IF EXISTS(SELECT 1 FROM AdminAccess WHERE ContactID = @ContactID AND Status In ('A'))              
   SET @UserType = 'Admin'             
   ELSE   
   --Added by Cognizant for Admin Only Issue --Start  
   BEGIN  
    --Modified by Cognizant for Defect #432 --Start Change     
   SET @UserType =Dbo.GetUserType(@ContactID);    
   SET @UserType =Dbo.GetExternalUserType(@ContactID,@UserType);   
   END   
   --Added by Cognizant for Admin Only Issue --End  
   --Added by Cognizant for Defect #432 --end Change      
      
   --ELSE IF EXISTS (SELECT 1 FROM dbo.RefPContacts WHERE ContactID = @ContactID AND NetworkUserID LIKE '%ACEPARTNER%')              
   --SET @UserType ='External'              
   --ELSE               
   --SET @UserType= 'Internal'             
  
  
  END            
 --Added by Cognizant for Defect #339 --End Change           
 END  
 Set @ReportDataType = (Select ReportDataType From UserReports Where ID = @ReportID)              
     PRINT @ReportDataType          
 IF @PageIndex IS NOT NULL    -- Pageindex =not null               
 BEGIN               
     SELECT @LayoutType=[LayoutType] FROM [UserReports]  WHERE ID = @ReportID           
 -- Get Question and Answer details - Result Data                
 If @ReportDataType = 'Current'  -- Pageindex =not null and Report Datatype=Current             
 Begin  
  
create table #temp1 (QuestionID int,Question nvarchar(2000),DataSource varchar(25),QuestionSetID int,QuestionSetName varchar(300),  
  ProductLineID int,ProductLineName varchar(300), RegionCode varchar(10),RegionName  varchar(50),  
  CountryCode  varchar(10),CountryName  varchar(200),ProductID int,ProductName varchar(300),ID INT,Answer nvarchar(4000),QuestionToAnswerMapID int,Version int,  
  Annotation nvarchar(4000),ModifiedDate datetime,  
  LineOfBuisness varchar(100),LineOfBuisnessID int, TotalCount int, CompanyName nvarchar(max),  
  QuestionOrder int,QuestionSetOrder int,QuestionSubSetOrder int,IsCompanySpecific int,QuestionSubSetName varchar(50),  
  EffectiveDate Nvarchar(50),ViewAccess varchar(25),   
  --Lakris- Changes Start  
  --AnswerStatus varchar(20))  
  AnswerStatus varchar(40))  
--Lakris- Changes End  
  
insert into #temp1   
 Select Distinct RQ.QuestionID, Q.Question, Q.DataSource, Q.QuestionSetID,QS.Name AS QuestionSetName,                 
  PL.ID AS ProductLineID,PL.Name AS ProductLineName,RR.RegionCode,RR.Description AS RegionName,                
  RC.CountryCode, RfC.CountryName, RP.ProductID, PL.Name+'-'+P.Name AS ProductName, AD.ID,  
  -- ad.answer,  
  case when Q.DataSource='AXCO' and AD.Status='Published'  and AD.Answer='Data Not Available' then ''  
 else  AD.Answer end as Answer,  
  ad.QuestionToAnswerMapID,   AD.version,   
  AD.Annotation, AD.ModifiedDate,               
  LOB.Name As LineOfBuisness, LOB.ID  As LineOfBuisnessID, NULL AS TotalCount,  
   --Modified by cognizant for #392 on 7th Aug 2015 - Start     
  REN.Name + (CASE WHEN QAM.IsFos = 1 THEN ' (FOS)'      
  ELSE '' END) + (CASE WHEN ISNULL(REN.EntityInfo,'') <>'' then '('+REN.EntityInfo +')' Else '' END ) as  CompanyName,       
  --Modified by cognizant for #392 on 7th Aug 2015 - end    
  q.OrderNO as QuestionOrder,          
  Qs.OrderNO as QuestionSetOrder ,qss.OrderNO  as QuestionSubSetOrder ,IsCompanySpecific  AS    IsCompanySpecific ,qss.Name as QuestionSubSetName,          
  --AD.EffectiveDate AS EffectiveDate,  
 'Not Provided' AS  EffectiveDate,  
  Q.ViewAccess as ViewAccess ,ad.Status as AnswerStatus               
  From ReportQuestions RQ                  
  left join ReportCountries RC On RQ.ReportID = RC.ReportID And RQ.Status = 'A' And RC.Status = 'A'                   
  left join ReportProducts RP On RQ.ReportID = RP.ReportID And RQ.Status = 'A' And RP.Status = 'A'                   
   left join QuestionToAnswerMap QAM On RQ.QuestionID = QAM.QuestionID And RC.CountryCode = QAM.CountryCode And RP.ProductID = QAM.ProductID And QAM.Status = 'A'   
   -- Added by s9kris -Start                 
    left join  AnswerDetails AD On QAM.ID = AD.QuestionToAnswerMapID And AD.IsExpired = 0   And AD.EffectiveDate <= @TodayDate And Ad.ExpirationDate >= @TodayDate   
 and AD.Version= ( select dbo.[UDF_GetLatestVersionAnswers](AD.QuestionToAnswerMapID,@TodayDate ) )        
 -- Added by s9kris -End  
  Join  Question Q On RQ.QuestionID = Q.ID                  
  Join  QuestionSet QS ON QS.ID=Q.QuestionSetID           
   left join QuestionSubSet QSS ON QSS.ID = Q.QuestionSubSetID                
  Join RefxCountries RfC On RC.CountryCode = RfC.CountryCode                  
  JOIN RefXRegions RR ON RR.RegionCode=RFC.RegionCode                
  Join Product P On RP.ProductID = P.ID                  
  JOIN ProductLines PL ON PL.ID=P.ProductLinesID                
  Join LineOfBusiness LOB On PL.LobID = LOB.ID          
  left join RefPEntityNames REN on QAM.EntityID=REN.EntityNameID  
   --Added by Cognizant  for #441   
   -- Commented by s9kris -Start     
  --  join (select MAX(version) as version ,QuestionToAnswerMapID from AnswerDetails where EffectiveDate <= @TodayDate and ExpirationDate >=@TodayDate  group by QuestionToAnswerMapID) maxanswer    
  --on ad.QuestionToAnswerMapID =   maxanswer.QuestionToAnswerMapID and ad.Version = maxanswer.version    
  -- Commented by s9kris -End         
  Where RQ.ReportID = @ReportID     
  --Added by Cognizant  for #438     
  AND  RfC.ExpirationDate >= GETDATE()            
  --Added by Cognizant for Defect #339 --Start Change              
  AND Q.ViewAccess IN (SELECT * FROM dbo.UDF_GetViewAccessByUserType(@UserType))                  
  --Added by Cognizant for Defect #339 --End Change             
  --Added by Cognizant for Defect #345 --Start Change             
  AND Q.ExpirationDate >= @TodayDate   
  
    union  
  
Select Distinct RQ.QuestionID, Q.Question, Q.DataSource, Q.QuestionSetID,QS.Name AS QuestionSetName,                 
  PL.ID AS ProductLineID,PL.Name AS ProductLineName,RR.RegionCode,RR.Description AS RegionName,                
  RC.CountryCode, RfC.CountryName, RP.ProductID, PL.Name+'-'+P.Name AS ProductName, AD.ID,   
 -- AD.Answer,  
 case when Q.DataSource='AXCO' and AD.Status='Published'  and AD.Answer='Data Not Available' then ''  
else  AD.Answer end as Answer,  
  ad.QuestionToAnswerMapID,   AD.version,   
  AD.Annotation, AD.ModifiedDate,               
  LOB.Name As LineOfBuisness, LOB.ID  As LineOfBuisnessID, NULL AS TotalCount,  
   --Modified by cognizant for #392 on 7th Aug 2015 - Start     
 REN.Name + (CASE WHEN QAM.IsFos = 1 THEN ' (FOS)'      
  ELSE '' END) + (CASE WHEN ISNULL(REN.EntityInfo,'') <>'' then '('+REN.EntityInfo +')' Else '' END ) as  CompanyName,        
  --Modified by cognizant for #392 on 7th Aug 2015 - end    
  q.OrderNO as QuestionOrder,          
  Qs.OrderNO as QuestionSetOrder ,qss.OrderNO  as QuestionSubSetOrder ,IsCompanySpecific  AS    IsCompanySpecific ,qss.Name as QuestionSubSetName,          
  --AD.EffectiveDate AS EffectiveDate,  
   'Not Provided' AS  EffectiveDate,  
  Q.ViewAccess as ViewAccess ,ad.Status as AnswerStatus                   
  From ReportQuestions RQ                  
  left join ReportCountries RC On RQ.ReportID = RC.ReportID And RQ.Status = 'A' And RC.Status = 'A'                   
  left join ReportProducts RP On RQ.ReportID = RP.ReportID And RQ.Status = 'A' And RP.Status = 'A'                   
   left join QuestionToAnswerMap QAM On RQ.QuestionID = QAM.QuestionID And RC.CountryCode = QAM.CountryCode And RP.ProductID = QAM.ProductID And QAM.Status = 'A'                  
    left join  AnswerDetails AD On QAM.ID = AD.QuestionToAnswerMapID And AD.IsExpired = 0     
    And AD.EffectiveDate <= @TodayDate And Ad.ExpirationDate >= @TodayDate         
  Join  Question Q On RQ.QuestionID = Q.ID                  
  Join  QuestionSet QS ON QS.ID=Q.QuestionSetID           
   left join QuestionSubSet QSS ON QSS.ID = Q.QuestionSubSetID                
  Join RefxCountries RfC On RC.CountryCode = RfC.CountryCode                  
  JOIN RefXRegions RR ON RR.RegionCode=RFC.RegionCode                
  Join Product P On RP.ProductID = P.ID                  
  JOIN ProductLines PL ON PL.ID=P.ProductLinesID                
  Join LineOfBusiness LOB On PL.LobID = LOB.ID          
  left join RefPEntityNames REN on QAM.EntityID=REN.EntityNameID      
  Where RQ.ReportID = @ReportID     
  --Added by Cognizant  for #438     
  AND  RfC.ExpirationDate >= GETDATE()   
  --Added by Cognizant for Defect #339 --Start Change            
  AND Q.ViewAccess IN (SELECT * FROM dbo.UDF_GetViewAccessByUserType(@UserType))  
  and ad.Version is null and ad.Answer  is null              
  --Added by Cognizant for Defect #339 --End Change           
  --Added by Cognizant for Defect #345 --Start Change           
  AND Q.ExpirationDate >= @TodayDate   
  
  
  
 IF @LayoutType='Product'                
  BEGIN           
  
   ;WITH CTE_Product AS(          
   --Modified by Cognizant for Company Reporting --Start Change                
   SELECT  ROW_NUMBER() OVER(ORDER BY ProductLineName,ProductName)AS RowNumber, ProductID From #temp1          
   group by ProductLineName,ProductName,ProductID  
   --Modified by Cognizant for Company Reporting --End Change                
  )                
  SELECT @tmpProductID=ProductID FROM CTE_Product WHERE RowNumber=@PageIndex                
  Select @tmpTotalCount = COUNT(distinct ProductID) FROM  #temp1   
  
  print @tmpProductID  
  print @tmpTotalCount     
  --select 'PageIndex is NOT NULL,Product' as Temptable     
  
  END            
  
 ELSE IF @LayoutType='Country'                
 BEGIN                
  ;WITH CTE_Country AS(           
  --Modified by Cognizant for Company Reporting --Start Change                
  SELECT  ROW_NUMBER() OVER(ORDER BY CountryName ASC)AS RowNumber,CountryCode From  #temp1          
  group by CountryName,CountryCode          
  --Modified by Cognizant for Company Reporting --End Change                
  )                
  SELECT @tmpCountryCode=CountryCode FROM CTE_Country WHERE RowNumber=@PageIndex                
  Select @tmpTotalCount = COUNT(distinct countrycode)  From #temp1               
  --select 'PageIndex is NOT NULL,Country' as Temptable  
 END                
  
 ELSE IF @LayoutType='Question'                
 BEGIN                
  ;WITH CTE_Question AS(             
  --Modified by Cognizant for Defect/Company Reporting #344 --Start Change              
  SELECT  ROW_NUMBER() OVER(ORDER BY QuestionSetOrder,QuestionSubSetOrder,QuestionOrder  ASC)AS RowNumber,QuestionID From #temp1          
  group by QuestionSetOrder,QuestionSubSetOrder,QuestionOrder,QuestionID          
  --Modified by Cognizant for Defect/Company Reporting #344 --End Change           
  )                
  SELECT @tmpQuestionID=QuestionID FROM CTE_Question WHERE RowNumber=@PageIndex                
  
  Select @tmpTotalCount = COUNT(distinct QuestionID) From #temp1    
  --select 'PageIndex is NOT NULL,Question' as Temptable            
 END          
  
 SELECT Distinct QuestionID, QuestionSetID,Question, DataSource, QuestionSetName,                 
 ProductLineID, ProductLineName,RegionCode,RegionName,CountryCode, CountryName, ProductID,                 
 ProductName, ID, Answer, Annotation, ModifiedDate, LineOfBuisness,  LineOfBuisnessID , CompanyName,             
 QuestionOrder, QuestionSetOrder , QuestionSubSetOrder, IsCompanySpecific, QuestionSubSetName,          
 EffectiveDate,ViewAccess,@tmpTotalCount AS TotalCount,AnswerStatus         
 FROM  #temp1          
 WHERE             
 ProductID=ISNULL(@tmpProductID,ProductID)                
 AND CountryCode=ISNULL(@tmpCountryCode,CountryCode)                
 AND QuestionID=ISNULL(@tmpQuestionID,QuestionID)            
 ORDER BY QuestionSetOrder , QuestionSubSetOrder,QuestionOrder,CompanyName    
   
 select 'PageIndex is NOT NULL- Current' as Temptable        
  
 End              
 Else              
 Begin     -- Pageindex =not null and Report Datatype <> Current            
  
  Set @VersionDate = (Select VersionDate From UserReports Where ID= @ReportID)              
  
  Select Distinct RQ.QuestionID, Q.Question, Q.DataSource, Q.QuestionSetID,QS.Name AS QuestionSetName,                 
  PL.ID AS ProductLineID,PL.Name AS ProductLineName,RR.RegionCode,RR.Description AS RegionName,                
  RC.CountryCode, RfC.CountryName, RP.ProductID, PL.Name+'-'+P.Name AS ProductName, AD.ID,   
  --AD.Answer,   
  case when Q.DataSource='AXCO' and AD.Status='Published'  and AD.Answer='Data Not Available' then ''  
 else  AD.Answer end as Answer,  
  AD.Annotation, AD.ModifiedDate,               
  LOB.Name As LineOfBuisness, LOB.ID  As LineOfBuisnessID, @tmpTotalCount AS TotalCount ,ren.Name + (CASE WHEN ISNULL(REN.EntityInfo,'') <>'' then '('+REN.EntityInfo +')'  Else '' END) as CompanyName,q.OrderNO as QuestionOrder,          
  Qs.OrderNO as QuestionSetOrder ,qss.OrderNO  as QuestionSubSetOrder,IsCompanySpecific  AS    IsCompanySpecific , qss.Name as QuestionSubSetName,          
  'Not Provided' AS  EffectiveDate,   
  Q.ViewAccess as ViewAccess,ad.Status as AnswerStatus  INTO #temp2            
  From ReportQuestions RQ                  
  Join ReportCountries RC On RQ.ReportID = RC.ReportID And RQ.Status = 'A' And RC.Status = 'A'                   
  Join ReportProducts RP On RQ.ReportID = RP.ReportID And RQ.Status = 'A' And RP.Status = 'A'                   
  Left Outer Join QuestionToAnswerMap QAM On RQ.QuestionID = QAM.QuestionID And RC.CountryCode = QAM.CountryCode And RP.ProductID = QAM.ProductID               
   join AnswerDetails AD On QAM.ID = AD.QuestionToAnswerMapID And AD.Status = 'Published' And               
  ((AD.EffectiveDate <= @TodayDate And AD.EffectiveDate >= @VersionDate) OR  (AD.IsExpired = 0 And AD.EffectiveDate <= @TodayDate And Ad.ExpirationDate >= @TodayDate))              
  Join Question Q On RQ.QuestionID = Q.ID                  
  JOIN QuestionSet QS ON QS.ID=Q.QuestionSetID           
  left outer join QuestionSubSet QSS ON QSS.ID = Q.QuestionSubSetID                
  Join RefxCountries RfC On RC.CountryCode = RfC.CountryCode              
  JOIN RefXRegions RR ON RR.RegionCode=RFC.RegionCode                
  Join Product P On RP.ProductID = P.ID                  
  JOIN ProductLines PL ON PL.ID=P.ProductLinesID                
  Join LineOfBusiness LOB On PL.LobID = LOB.ID              
  left join RefPEntityNames REN on QAM.EntityID=REN.EntityNameID              
  Where RQ.ReportID = @ReportID            
  --Added by Cognizant  for #438     
  AND  RfC.ExpirationDate >= GETDATE()        
  --Added by Cognizant for Defect #339 --Start Change              
  AND Q.ViewAccess IN (SELECT * FROM dbo.UDF_GetViewAccessByUserType(@UserType))               
  --Added by Cognizant for Defect #339 --End Change          
  --Added by Cognizant for Defect #344 --Start Change           
  order by Qs.OrderNO,QSS.OrderNO,Q.OrderNO          
  --Added by Cognizant for Defect #344 --End Change           
  
  
  IF @LayoutType='Country'                
 BEGIN                
  ;WITH CTE_Country AS(           
  --Modified by Cognizant for Company Reporting --Start Change                
  SELECT  ROW_NUMBER() OVER(ORDER BY CountryName ASC)AS RowNumber,CountryCode From  #temp2          
  group by CountryName,CountryCode          
  --Modified by Cognizant for Company Reporting --End Change                
  )                
  SELECT @tmpCountryCode=CountryCode FROM CTE_Country WHERE RowNumber=@PageIndex                
  Select @tmpTotalCount = COUNT(distinct countrycode)  From #temp2     
  
 END                
  
  
 SELECT Distinct QuestionID, QuestionSetID,Question, DataSource, QuestionSetName,                 
 ProductLineID, ProductLineName,RegionCode,RegionName,CountryCode, CountryName, ProductID,                 
 ProductName, ID, Answer, Annotation, ModifiedDate, LineOfBuisness,  LineOfBuisnessID , CompanyName,             
 QuestionOrder, QuestionSetOrder , QuestionSubSetOrder, IsCompanySpecific, QuestionSubSetName,          
 EffectiveDate,ViewAccess,@tmpTotalCount AS TotalCount ,AnswerStatus         
 FROM  #temp2          
 WHERE                
 CountryCode=ISNULL(@tmpCountryCode,CountryCode)                 
 ORDER BY QuestionSetOrder , QuestionSubSetOrder,QuestionOrder,CompanyName          
  
 select 'PageIndex is NOT NULL- NOT Current' as Temptable   
 End              
  
 END                
 ELSE      -- Pageindex =  null              
 BEGIN     
  SELECT @LayoutType=[LayoutType] FROM [UserReports]  WHERE ID = @ReportID   
  
create table #tempexcel (QuestionID int,Question nvarchar(4000),DataSource varchar(25),QuestionSetID int,QuestionSetName varchar(300),  
  ProductLineID int,ProductLineName varchar(300), RegionCode varchar(10),RegionName  varchar(50),  
  CountryCode  varchar(10),CountryName  varchar(200),ProductID int,ProductName varchar(300),ID INT,Answer nvarchar(4000),QuestionToAnswerMapID int,Version int,  
  Annotation nvarchar(4000),ModifiedDate datetime,  
  LineOfBuisness varchar(100),LineOfBuisnessID int, TotalCount int, CompanyName nvarchar(max),  
  QuestionOrder int,QuestionSetOrder int,QuestionSubSetOrder int,IsCompanySpecific int,QuestionSubSetName varchar(50),  
  EffectiveDate Nvarchar(50),ViewAccess varchar(25), AnswerStatus varchar(20),CompanyType varchar(25))  
  
            
 -- Get Question and Answer details - Result Data                
 If @ReportDataType = 'Current'     -- Pageindex =  null and Report Datatype = Current            
 Begin   
 --select 1  
insert into #tempexcel                 
 Select Distinct RQ.QuestionID, Q.Question, Q.DataSource, Q.QuestionSetID,QS.Name AS QuestionSetName,                 
  PL.ID AS ProductLineID,PL.Name AS ProductLineName,RR.RegionCode,RR.Description AS RegionName,                
  RC.CountryCode, RfC.CountryName, RP.ProductID, PL.Name+'-'+P.Name AS ProductName, AD.ID,   
  case when ad.status ='Published'   
  then  (case when Q.DataSource='AXCO' and AD.Status='Published'  and AD.Answer='Data Not Available' then ''  
    else  AD.Answer end ) else ' ' end as Answer,  
    
  
  ad.QuestionToAnswerMapID,   AD.version,   
  case when ad.status ='Published' then AD.Annotation else null end as Annotation,   
  case when ad.status ='Published' then AD.ModifiedDate else null  end as ModifiedDate,                
  LOB.Name As LineOfBuisness, LOB.ID  As LineOfBuisnessID, NULL AS TotalCount,  
    REN.Name + (CASE WHEN QAM.IsFos = 1 THEN '(FOS)'      
  ELSE '' END)+(CASE WHEN ISNULL(REN.EntityInfo,'') <>'' then '('+REN.EntityInfo +')'  Else '' END) as CompanyName,q.OrderNO as QuestionOrder,          
  Qs.OrderNO as QuestionSetOrder ,qss.OrderNO  as QuestionSubSetOrder ,IsCompanySpecific  AS    IsCompanySpecific ,qss.Name as QuestionSubSetName,          
  case when ad.status ='Published' then 'Not Provided' else null  end as EffectiveDate,  
  Q.ViewAccess as ViewAccess  ,ad.Status as AnswerStatus ,--Q.EntityType as   CompanyType  ,  
  CASE WHEN QAM.EntityID IS NULL THEN NULL  ELSE           
  CASE WHEN QAM.IsFos = 1 THEN 'FOS'  ELSE   
  CASE WHEN (SELECT  EntityNameRoleCode FROM RefPEntityNames   WHERE EntityNameID = QAM.EntityID) = 'AFF' THEN 'CHUBB'  ELSE 'Network Partner'  
     END  
     END  
      END AS CompanyType       
  From ReportQuestions RQ                  
  left join ReportCountries RC On RQ.ReportID = RC.ReportID And RQ.Status = 'A' And RC.Status = 'A'                   
  left join ReportProducts RP On RQ.ReportID = RP.ReportID And RQ.Status = 'A' And RP.Status = 'A'                   
   left join QuestionToAnswerMap QAM On RQ.QuestionID = QAM.QuestionID And RC.CountryCode = QAM.CountryCode And RP.ProductID = QAM.ProductID And QAM.Status = 'A'                  
    -- Added by s9kris -Start   
   left join  AnswerDetails AD On QAM.ID = AD.QuestionToAnswerMapID And AD.IsExpired = 0   And AD.EffectiveDate <= @TodayDate And Ad.ExpirationDate >= @TodayDate      
   and AD.Version= ( select dbo.[UDF_GetLatestVersionAnswers](AD.QuestionToAnswerMapID,@TodayDate ) )    
    -- Added by s9kris -End   
  Join  Question Q On RQ.QuestionID = Q.ID                  
  Join  QuestionSet QS ON QS.ID=Q.QuestionSetID           
   left join QuestionSubSet QSS ON QSS.ID = Q.QuestionSubSetID                
  Join RefxCountries RfC On RC.CountryCode = RfC.CountryCode                  
  JOIN RefXRegions RR ON RR.RegionCode=RFC.RegionCode                
  Join Product P On RP.ProductID = P.ID                  
  JOIN ProductLines PL ON PL.ID=P.ProductLinesID                
  Join LineOfBusiness LOB On PL.LobID = LOB.ID          
  left join RefPEntityNames REN on QAM.EntityID=REN.EntityNameID  
 --Added by Cognizant  for #441   
  -- Commented by s9kris -Start     
  --  join (select MAX(version) as version ,QuestionToAnswerMapID from AnswerDetails where  EffectiveDate <= @TodayDate and ExpirationDate >=@TodayDate  group by QuestionToAnswerMapID) maxanswer    
  --on ad.QuestionToAnswerMapID =   maxanswer.QuestionToAnswerMapID and ad.Version = maxanswer.version    
   -- Commented by s9kris -Start          
  Where RQ.ReportID = @ReportID    
  --Added by Cognizant  for #438     
  AND  RfC.ExpirationDate >= GETDATE()            
  --Added by Cognizant for Defect #339 --Start Change              
  AND Q.ViewAccess IN (SELECT * FROM dbo.UDF_GetViewAccessByUserType(@UserType))                  
  --Added by Cognizant for Defect #339 --End Change             
  --Added by Cognizant for Defect #345 --Start Change             
  AND Q.ExpirationDate >= @TodayDate     
  
    union  
  
   Select Distinct RQ.QuestionID, Q.Question, Q.DataSource, Q.QuestionSetID,QS.Name AS QuestionSetName,                 
  PL.ID AS ProductLineID,PL.Name AS ProductLineName,RR.RegionCode,RR.Description AS RegionName,                
  RC.CountryCode, RfC.CountryName, RP.ProductID, PL.Name+'-'+P.Name AS ProductName, AD.ID,  
    -- case when ad.status ='Published' then AD.Answer else ' ' end as Answer,  
  case when ad.status ='Published'   
  then  (case when Q.DataSource='AXCO' and AD.Status='Published'  and AD.Answer='Data Not Available' then ''  
    else  AD.Answer end ) else ' ' end as Answer,  
   ad.QuestionToAnswerMapID,  AD.version,   
  case when ad.status ='Published' then AD.Annotation else null end as Annotation,   
  case when ad.status ='Published' then AD.ModifiedDate else null  end as ModifiedDate,         
  LOB.Name As LineOfBuisness, LOB.ID  As LineOfBuisnessID, NULL AS TotalCount,  REN.Name + (CASE WHEN QAM.IsFos = 1 THEN '(FOS)'      
  ELSE '' END)+(CASE WHEN ISNULL(REN.EntityInfo,'') <>'' then '('+REN.EntityInfo +')'  Else '' END) as CompanyName,q.OrderNO as QuestionOrder,          
  Qs.OrderNO as QuestionSetOrder ,qss.OrderNO  as QuestionSubSetOrder ,IsCompanySpecific  AS    IsCompanySpecific ,qss.Name as QuestionSubSetName,          
   case when ad.status ='Published' then 'Not Provided' else null  end as EffectiveDate,   
  Q.ViewAccess as ViewAccess ,ad.Status as AnswerStatus ,--Q.EntityType as   CompanyType   
  CASE WHEN QAM.EntityID IS NULL THEN NULL  ELSE           
  CASE WHEN QAM.IsFos = 1 THEN 'FOS'  ELSE   
  CASE WHEN (SELECT  EntityNameRoleCode FROM RefPEntityNames   WHERE EntityNameID = QAM.EntityID) = 'AFF' THEN 'CHUBB'  ELSE 'Network Partner'  
     END  
     END  
      END AS CompanyType                
  From ReportQuestions RQ                  
  left join ReportCountries RC On RQ.ReportID = RC.ReportID And RQ.Status = 'A' And RC.Status = 'A'                   
  left join ReportProducts RP On RQ.ReportID = RP.ReportID And RQ.Status = 'A' And RP.Status = 'A'                   
   left join QuestionToAnswerMap QAM On RQ.QuestionID = QAM.QuestionID And RC.CountryCode = QAM.CountryCode And RP.ProductID = QAM.ProductID And QAM.Status = 'A'                  
    left join  AnswerDetails AD On QAM.ID = AD.QuestionToAnswerMapID And AD.IsExpired = 0   And AD.EffectiveDate <= @TodayDate And Ad.ExpirationDate >= @TodayDate            
  Join  Question Q On RQ.QuestionID = Q.ID                  
  Join  QuestionSet QS ON QS.ID=Q.QuestionSetID           
   left join QuestionSubSet QSS ON QSS.ID = Q.QuestionSubSetID                
  Join RefxCountries RfC On RC.CountryCode = RfC.CountryCode                  
  JOIN RefXRegions RR ON RR.RegionCode=RFC.RegionCode                
  Join Product P On RP.ProductID = P.ID                  
  JOIN ProductLines PL ON PL.ID=P.ProductLinesID                
  Join LineOfBusiness LOB On PL.LobID = LOB.ID          
  left join RefPEntityNames REN on QAM.EntityID=REN.EntityNameID      
  Where RQ.ReportID = @ReportID      
    --Added by Cognizant  for #438     
  AND  RfC.ExpirationDate >= GETDATE()           
  --Added by Cognizant for Defect #339 --Start Change              
  AND Q.ViewAccess IN (SELECT * FROM dbo.UDF_GetViewAccessByUserType(@UserType))    
  and ad.Version is null and ad.Answer  is null                
  --Added by Cognizant for Defect #339 --End Change             
  --Added by Cognizant for Defect #345 --Start Change             
  AND Q.ExpirationDate >= @TodayDate     
    order by Qs.OrderNO ,QSS.OrderNO ,Q.OrderNO ,CompanyName      
   
   
  ---- pivot concept start  
  
  
    
 DECLARE   @PivotColumns AS NVARCHAR(MAX)  
 DECLARE   @SQLQuery AS NVARCHAR(MAX)  
  DECLARE @colalias AS NVARCHAR(MAX)   
  
 IF @LayoutType='PRODUCT'    
 BEGIN   
 SELECT   @PivotColumns= COALESCE(@PivotColumns + ',','') + QUOTENAME(ProductName)  
FROM (SELECT DISTINCT ProductName FROM #tempexcel  ) AS PivotExample  
  
  
select distinct ProductName as Productalias  into #tempProductalias from  #tempexcel   
--SELECT   @PivotColumns  
 --SELECT 1  
 --select * from #tempexcel  
    
  SET   @SQLQuery =   
 N'SELECT CountryName as Country ,CompanyName as Company ,CompanyType as [Company Type],  
 DataSource as [Source],ViewAccess as [View],Question,'+@PivotColumns+'  
  FROM (  
 SELECT CountryName ,CompanyName ,CompanyType,DataSource,ViewAccess,Question,  
 case  
    when '+cast(@DisplayModifiedDate as varchar(1))+'=1   
  
 then(   
 (case when isnull(ANSWER,'''')='''' then ''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'' else isnull(ANSWER,'''') end)   
 + (case  when isnull(Annotation,'''')=''''  then ''''  else + ''<!DOCTYPE html><html><head></head><body><p><ul><li>Annotation:</li></ul></p></body></html>''+isnull(Annotation,'''')  end)   
   
 + (case when (isnull(ANSWER,'''')!='''') or  ( isnull(Annotation,'''')!='''')  or (  ( isnull(ANSWER,'''')!='''') and  ( isnull(Annotation,'''')!=''''))  
 then   +'+Char(10)+' '' <!DOCTYPE html><html><body><p><ul><li>Last Updated:</li></ul></p></body></html> ''+  CONVERT(VARCHAR(10),  ModifiedDate, 126) else '''' end) )  
  
 else  
    ( (case when isnull(ANSWER,'''')='''' then ''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'' else isnull(ANSWER,'''') end) +   
   (case  when isnull(Annotation,'''')=''''  then ''''  else + ''<!DOCTYPE html><html><head></head><body><p><ul><li>Annotation: </li></ul></p></body></html>''+isnull(Annotation,'''')  end) )  
   end  as ANSWER   ,  
  
   ProductName  
   FROM #tempexcel      
     
   )T  
   PIVOT  
   (  
   MAX(ANSWER) FOR ProductName IN('+@PivotColumns+')  
  
   ) AS pvt'  
      
     
   -- select @sqlquery    
   END   
  -- Commented to Included null values in #tempexcel table: where   ( isnull(ANSWER,'''') <> '''' or isnull(Annotation,'''') <> '''')   
  
   IF @LayoutType='Country'  OR @LayoutType='Question'  
   BEGIN  
    
  --- Get distict Prod ,Country combo and insert into Temp table   
  select     Productname ,Countryname,companyname  ,CompanyType into #tempgroupby  from #tempexcel   
   where IsCompanySpecific=1    and   isnull( CompanyName,'')<>''   
   group by ProductName,CountryName ,companyname  ,CompanyType  
  
   -- AXCO answers combined  with any one of the company specific rows  (Commented below as this scenario is not  required)  
 --  SELECT      * into #tempCompspecific FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY Productname,Countryname ORDER BY CompanyType) AS rownum  
 --  FROM #tempgroupby) t1   
 --where rownum=1   
  
  ------------- Tempmerge table is created  -1. (AXCO & non-axco-non-CS) Non company spcific answers are combined with all the combination of comp specific rows  
  select tr.QuestionID,tr.Question,tr.DataSource,tr.QuestionSetID,tr.QuestionSetName,tr.ProductLineID,tr.ProductLineName,tr.RegionCode,  
tr.RegionName,tr.CountryCode,tr.CountryName,tr.ProductID,tr.ProductName,tr.ID,tr.Answer,tr.QuestionToAnswerMapID,tr.Version,tr.Annotation,  
tr.ModifiedDate,tr.LineOfBuisness,tr.LineOfBuisnessID,tr.TotalCount,TC.CompanyName,tr.QuestionOrder,tr.QuestionSetOrder,tr.QuestionSubSetOrder,  
case when isnull(tc.CompanyType,'')='' then 0 else 1 end  as IsCompanySpecific,tr.QuestionSubSetName,tr.EffectiveDate,tr.ViewAccess,tr.AnswerStatus,TC.CompanyType  
  into #tempmerge  
    from #tempexcel tr   
  left  join    #tempgroupby TC on tr.CountryName=TC.CountryName  and tr.ProductName=TC.ProductName    
  -- Modified for Item 39 -Start         
 where tr.IsCompanySpecific=0  
  
  
 ----- 2. Comp specific rows inserted  
 insert into #tempmerge  
   select * from #tempexcel tr where tr.IsCompanySpecific=1      
      
    -- Modified for Item 39 -End  
    
   
  
--  SELECT   @PivotColumns= COALESCE(@PivotColumns + ',','') + QUOTENAME(Question)  
--FROM (SELECT (Question+'('+'Datasource-'+Datasource+')'+'('+'View-'+ViewAccess+')') as Question  FROM #tempexcel   
--group by Question ,Datasource,ViewAccess ) AS PivotExample  
  
-- Quotename returns  upto nvarchar(128)   
-- SELECT   @PivotColumns= COALESCE(@PivotColumns + ',','') + QUOTENAME(Question)  
--FROM (SELECT distinct  Question  FROM #tempexcel  ) AS PivotExample  
  
--SELECT @colalias = ISNULL(@colalias + ', ', '') + QUOTENAME(TempAlias.Question) + ' As ' + QUOTENAME(TempAlias.Questionalias)  FROM   
--(SELECT   (Question+'('+'Source-'+Datasource+')'+'('+'View-'+ViewAccess+')') as Questionalias,Question  FROM #tempexcel   
--group by Question ,Datasource,ViewAccess ) AS TempAlias   
  
   
 --select * from #tempmerge where Questionid in(1,126) ;  
 --set @PivotColumns= (select  distinct Questionid    from  #tempmerge  )  
 --select @PivotColumns=stuff( (select ','+ '['+convert(varchar(100),Question)+']' from #tempPivotColumn for XML PAth('')),1,1,'')   
   
 -- Question ID as asc --Start  
 SELECT distinct  QuestionId,Question  into #tempQuest FROM #tempexcel   order by QuestionId asc  
 -- Question ID as asc --End  
  
 SELECT   @PivotColumns= COALESCE(@PivotColumns + ',','') + QUOTENAME(QuestionId)  
 FROM (SELECT    QuestionId  FROM #tempQuest    ) AS PivotExample  
  
 -- Question ID as asc --Start  
 SELECT   TempAlias.Questionalias  as Questionalias ,TempAlias.Question as  Question ,QuestionId into #tempQuestionalias FROM   
(SELECT   (Question +'('+'Source-'+Datasource+')'+'('+'View-'+ViewAccess+')') as Questionalias, '['+Question+']' as Question,QuestionId   
 FROM #tempexcel   
 group by Question ,Datasource,ViewAccess,QuestionId  ) AS TempAlias    
 -- Question ID as asc --End  
  
--select @colalias=stuff( (select ','+ Questionalias from #tempQuestionalias for XML PAth('')),1,1,'')  
  
  
IF OBJECT_ID('TEMPDB.dbo.##tempExec') IS NOT NULL DROP TABLE ##tempExec  
  
  
  
SET   @SQLQuery =   
 N'SELECT CountryName as Country ,CompanyName as Company ,CompanyType as [Company Type],  
 ProductName as Product,     '+@PivotColumns+'      
 into ##tempExec  
 FROM (  
  SELECT distinct CountryName ,CompanyName ,CompanyType, questionid,  
case  
    when '+cast(@DisplayModifiedDate as varchar(1))+'=1   
  
 then(   
 (case when isnull(ANSWER,'''')='''' then ''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'' else isnull(ANSWER,'''') end)   
 + (case  when isnull(Annotation,'''')=''''  then ''''  else   '' <!DOCTYPE html><html><head></head><body><p><ul><li>Annotation:</li></ul></p></body></html>  '' + isnull(Annotation,'''')  end)   
   
 + (case when (isnull(ANSWER,'''')!='''') or  ( isnull(Annotation,'''')!='''')  or (  ( isnull(ANSWER,'''')!='''') and  ( isnull(Annotation,'''')!=''''))  
 then   +'+Char(10)+' '' <!DOCTYPE html><html><body><p><ul><li>Last Updated:</li></ul></p></body></html>''+  CONVERT(VARCHAR(10),  ModifiedDate, 126) else '''' end)   
 )  
  
 else  
    ( (case when isnull(ANSWER,'''')='''' then ''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'' else isnull(ANSWER,'''') end) +   
   (case  when isnull(Annotation,'''')=''''  then ''''  else  ''<!DOCTYPE html><html><head></head><body><p><ul><li>Annotation:</li></ul></p></body></html>''+isnull(Annotation,'''')  end) )  
   end  as ANSWER   ,  
  
 ProductName   
    FROM #tempmerge      
   )T  
   PIVOT  
   (  
   MAX(ANSWER) FOR questionid IN('+@PivotColumns+')  
  
   ) AS pvt'  
     
       
    END  
   -- Commented to Included null values in #tempexcel table: where   ( isnull(ANSWER,'''') <> '''' or isnull(Annotation,'''') <> '''')   
--Execute dynamic query  
  
IF @LayoutType='PRODUCT'   
Begin  
EXEC sp_executesql @SQLQuery  
End  
  IF @LayoutType='Country'  OR @LayoutType='Question'  
Begin  
    
  EXEC sp_executesql @SQLQuery  
     
   --- Comp specific rows of Country-Product combination   
  select   *   
    into #tempcountprod   
   from  (SELECT *, ROW_NUMBER() OVER (PARTITION BY T.product,T.country  ORDER BY T.[Company Type] desc) AS rownum  
      from   
      (select  distinct  * from ##tempExec where isnull(company,'')<>''  ) T )t1    
 where rownum=1  
    
    
   DECLARE @SQL nvarchar(max)  
    
   Declare  @QuestID nvarchar(max)  
  
  SELECT   @QuestID= COALESCE(@QuestID + 'and ','') + '(isnull(NCS.'+QUOTENAME(QuestionId)+','''')='''' '+ 'or  isnull(NCS.'+QUOTENAME(QuestionId)+','''')=''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'')'  
  FROM (SELECT    QuestionId  FROM #tempQuest    ) AS Quest  
  
 --- Remove the Non comp specific blank rows  of same prod country combination   
  
SET @SQL = ' DELETE NCS    
 from #tempcountprod CS   
 inner join ##tempexec NCS on CS.Country=NCS.Country and CS.Product=NCS.Product  
  
  where isnull(NCS.company,'''')=''''  '  
      
  
IF @QuestID IS NOT NULL  
 SET @SQL = @SQL + 'and'+ @QuestID  
   
    
EXEC(@SQL)  
     
      select * from ##tempExec  
   
 END  
  
IF @LayoutType='PRODUCT'   Begin  
 select * from #tempProductalias ;  
End  
  IF @LayoutType='Country'  OR @LayoutType='Question'  
Begin  
-- Question ID as asc --Start  
 select * from #tempQuestionalias  order by QuestionID asc  
 -- Question ID as asc --End  
 END   
  ---- pivot concept end      
 End            
 Else              
 Begin   --  Pageindex =  null and Report Datatype <> Current              
  
      Set @VersionDate = (Select VersionDate From UserReports Where ID= @ReportID)              
     
  
  
  insert into #tempexcel    
  Select Distinct RQ.QuestionID, Q.Question, Q.DataSource, Q.QuestionSetID,QS.Name AS QuestionSetName,                 
  PL.ID AS ProductLineID,PL.Name AS ProductLineName,RR.RegionCode,RR.Description AS RegionName,                
  RC.CountryCode, RfC.CountryName, RP.ProductID, PL.Name+'-'+P.Name AS ProductName, AD.ID,   
  --AD.Answer,   
  case when Q.DataSource='AXCO' and AD.Status='Published'  and AD.Answer='Data Not Available' then ''  
else  AD.Answer end as Answer,  
  QAM.ID,ad.version,  
  AD.Annotation, AD.ModifiedDate,               
  LOB.Name As LineOfBuisness, LOB.ID  As LineOfBuisnessID, NULL AS TotalCount, REN.Name + CASE WHEN QAM.IsFos = 1 THEN '(FOS)'      
  ELSE '' END as CompanyName,q.OrderNO as QuestionOrder,          
  Qs.OrderNO as QuestionSetOrder ,qss.OrderNO  as QuestionSubSetOrder,IsCompanySpecific  AS    IsCompanySpecific ,qss.Name as QuestionSubSetName,          
  --AD.EffectiveDate AS EffectiveDate,  
  'Not Provided' AS  EffectiveDate,   
  Q.ViewAccess as ViewAccess,  
  ad.Status as AnswerStatus ,--Q.EntityType as   CompanyType             
  CASE WHEN QAM.EntityID IS NULL THEN NULL  ELSE           
  CASE WHEN QAM.IsFos = 1 THEN 'FOS'  ELSE   
  CASE WHEN (SELECT  EntityNameRoleCode FROM RefPEntityNames   WHERE EntityNameID = QAM.EntityID) = 'AFF' THEN 'CHUBB'  ELSE 'Network Partner'  
     END  
     END  
      END AS CompanyType   
  From ReportQuestions RQ                  
  Join ReportCountries RC On RQ.ReportID = RC.ReportID And RQ.Status = 'A' And RC.Status = 'A'                   
  Join ReportProducts RP On RQ.ReportID = RP.ReportID And RQ.Status = 'A' And RP.Status = 'A'                   
  Left Outer Join QuestionToAnswerMap QAM On RQ.QuestionID = QAM.QuestionID And RC.CountryCode = QAM.CountryCode And RP.ProductID = QAM.ProductID                 
    Join AnswerDetails AD On QAM.ID = AD.QuestionToAnswerMapID And AD.Status = 'Published' And               
  ((AD.EffectiveDate <= @TodayDate And AD.EffectiveDate >= @VersionDate) OR  (AD.IsExpired = 0 And AD.EffectiveDate <= @TodayDate And Ad.ExpirationDate >= @TodayDate))              
  Join Question Q On RQ.QuestionID = Q.ID                  
  JOIN QuestionSet QS ON QS.ID=Q.QuestionSetID           
  left outer join QuestionSubSet QSS ON QSS.ID = Q.QuestionSubSetID                  
  Join RefxCountries RfC On RC.CountryCode = RfC.CountryCode                  
  JOIN RefXRegions RR ON RR.RegionCode=RFC.RegionCode                
  Join Product P On RP.ProductID = P.ID                  
  JOIN ProductLines PL ON PL.ID=P.ProductLinesID                
  Join LineOfBusiness LOB On PL.LobID = LOB.ID           
  left join RefPEntityNames REN on QAM.EntityID=REN.EntityNameID                 
  Where RQ.ReportID = @ReportID          
    --Added by Cognizant  for #438     
  AND  RfC.ExpirationDate >= GETDATE()           
  --Added by Cognizant for Defect #339 --Start Change              
  AND Q.ViewAccess IN (SELECT * FROM dbo.UDF_GetViewAccessByUserType(@UserType))                  
  --Added by Cognizant for Defect #339 --End Change             
  --Added by Cognizant for Defect #344 --Start Change             
  order by Qs.OrderNO ,QSS.OrderNO ,Q.OrderNO ,CompanyName             
  --Added by Cognizant for Defect #344 --End Change    
    
  ---- pivot concept start  
  
     
   
 IF @LayoutType='Product'    
 BEGIN   
 SELECT   @PivotColumns= COALESCE(@PivotColumns + ',','') + QUOTENAME(ProductName)  
FROM (SELECT DISTINCT ProductName FROM #tempexcel  ) AS PivotExample  
  
  
  
select distinct ProductName as Productalias  into #tempProductalias1 from  #tempexcel   
--SELECT   @PivotColumns  
  --SELECT 1  
 --select * from #tempexcel  
    
  SET   @SQLQuery =   
 N'SELECT CountryName as Country ,CompanyName as Company ,CompanyType as [Company Type],  
 DataSource as [Source],ViewAccess as [View],Question,'+@PivotColumns+'  
  FROM (  
 SELECT CountryName ,CompanyName ,CompanyType,DataSource,ViewAccess,Question,  
 case  
    when '+cast(@DisplayModifiedDate as varchar(1))+'=1   
  
 then(   
 (case when isnull(ANSWER,'''')='''' then ''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'' else isnull(ANSWER,'''') end) + (case  when isnull(Annotation,'''')=''''  then ''''  else  ''<!DOCTYPE html><html><head></head><body><p>
<ul><li>Annotation:</li></ul></p></body></html>''+isnull(Annotation,'''')  end)   
 + (case when (isnull(ANSWER,'''')!='''') or  ( isnull(Annotation,'''')!='''')  or (  ( isnull(ANSWER,'''')!='''') and  ( isnull(Annotation,'''')!=''''))  
 then  +'+Char(10)+' ''<!DOCTYPE html><html><body><p><ul><li>Last Updated:</li></ul></p></body></html> '' + CONVERT(VARCHAR(10),  ModifiedDate, 126) else '''' end) )  
  
 else  
    ( (case when isnull(ANSWER,'''')='''' then ''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'' else isnull(ANSWER,'''') end) +   
   (case  when isnull(Annotation,'''')=''''  then ''''  else  ''<!DOCTYPE html><html><head></head><body><p><ul><li>Annotation:</li></ul></p></body></html>''+isnull(Annotation,'''')  end) )  
   end  as ANSWER   ,  
  
 ProductName  
   FROM #tempexcel     
    
   )T  
   PIVOT  
   (  
   MAX(ANSWER) FOR ProductName IN('+@PivotColumns+')  
  
   ) AS pvt'  
   --SELECT   @SQLQuery  
   END   
  -- Commented to Included null values in #tempexcel table: where   ( isnull(ANSWER,'''') <> '''' or isnull(Annotation,'''') <> '''')   
   IF @LayoutType='Country'  OR @LayoutType='Question'  
   BEGIN  
  
  
      
------ Company specific answers <> null   
--select  CountryName,CompanyType,ProductName ,CompanyName   
--into #tempCompspecific1  
-- from #tempexcel      
--where       
--     ( IsCompanySpecific=1 and isnull( Answer,'')<>'')  
--   group by CountryName,CompanyType,ProductName ,CompanyName  
  
  
---- Axco Answers updated as Company Specific for answers <> null   
  
--  --  select tr.* from #tempexcel tr   
--  --inner  join  #tempCompspecific1 T on tr.CountryName=t.CountryName  and tr.ProductName=t.ProductName  
--  --  where tr.datasource='AXCO'    
  
  -- update tr set   
  -- tr.IsCompanySpecific=1 ,tr.CompanyName=TC.CompanyName,tr.CompanyType=TC.CompanyType  
  -- from #tempexcel tr   
  --inner  join  #tempCompspecific1 TC on tr.CountryName=TC.CountryName  and tr.ProductName=TC.ProductName  
  --  where tr.datasource='AXCO'  and IsCompanySpecific=0   
  
  
   --- Get distict Prod ,Country combo and insert into Temp table   
  select     Productname ,Countryname,companyname  ,CompanyType into #tempgroupby1  from #tempexcel   
   where IsCompanySpecific=1 and   isnull( CompanyName,'')<>''   
   group by ProductName,CountryName ,companyname  ,CompanyType  
  
  
 --  SELECT      * into #tempCompspecific1 FROM (SELECT *, ROW_NUMBER() OVER (PARTITION BY Productname,Countryname ORDER BY CompanyType) AS rownum  
 --  FROM #tempgroupby1) t1   
 --where rownum=1  
  
  ------------- Tempmerge table is created  -1. Non -Comp specific  rows are inserted ( AXCO & non-axco-non Comp specific )  
  select tr.QuestionID,tr.Question,tr.DataSource,tr.QuestionSetID,tr.QuestionSetName,tr.ProductLineID,tr.ProductLineName,tr.RegionCode,  
tr.RegionName,tr.CountryCode,tr.CountryName,tr.ProductID,tr.ProductName,tr.ID,tr.Answer,tr.QuestionToAnswerMapID,tr.Version,tr.Annotation,  
tr.ModifiedDate,tr.LineOfBuisness,tr.LineOfBuisnessID,tr.TotalCount,TC.CompanyName,tr.QuestionOrder,tr.QuestionSetOrder,tr.QuestionSubSetOrder,  
case when isnull(tc.CompanyType,'')='' then 0 else 1 end  as IsCompanySpecific,tr.QuestionSubSetName,tr.EffectiveDate,tr.ViewAccess,tr.AnswerStatus,TC.CompanyType  
  into #tempmerge1  
    from #tempexcel tr   
  left  join    #tempgroupby1 TC on tr.CountryName=TC.CountryName  and tr.ProductName=TC.ProductName  
       
    -- Modified for Item 39 -Start  
    --where tr.datasource='AXCO'  and IsCompanySpecific=0  and   isnull( Answer,'')<>''   
 where  tr.IsCompanySpecific=0      
  
 ----- 2. Comp specific rows inserted  
 insert into #tempmerge  
   select * from #tempexcel tr where tr.IsCompanySpecific=1     
        
    -- Modified for Item 39 -End  
  
 ------- 2. non AXCO rows  ,Not a Company Specific and Answer NOT NULL  inserted  
 --insert into #tempmerge1  
 --  select * from #tempexcel tr where DataSource <>'AXCO'  and  isnull(CompanyName,'') = ''  and   isnull( Answer,'')<>''   
  
 -- ----- 3. non AXCO rows  , a Company Specific and Answer Null/NotNull inserted  
 -- insert into #tempmerge1  
 -- select * from #tempexcel tr where DataSource <>'AXCO'  and isnull( CompanyName,'')<>''  
---start Assign @Pivotcolumns values and Table #tempQuestionalias1  
   
 -- select distinct Question  into #tempPivotColumn1 from  #tempexcel    
 --select @PivotColumns=stuff( (select ','+ '['+convert(varchar(100),Question)+']' from #tempPivotColumn1 for XML PAth('')),1,1,'')   
  
  SELECT distinct  QuestionId,Question  into #tempQuest1 FROM #tempexcel   order by question asc  
  
 SELECT   @PivotColumns= COALESCE(@PivotColumns + ',','') + QUOTENAME(QuestionId)  
 FROM (SELECT    QuestionId  FROM #tempQuest1    ) AS PivotExample  
  
   
  
 SELECT    TempAlias.Questionalias   as Questionalias,TempAlias.Question as Question   into #tempQuestionalias1 FROM   
(SELECT   (Question +'('+'Source-'+Datasource+')'+'('+'View-'+ViewAccess+')') as Questionalias, '['+Question+']' as Question   
 FROM #tempexcel   
 group by Question ,Datasource,ViewAccess ) AS TempAlias   
  
--select @colalias=stuff( (select ','+ Questionalias from #tempQuestionalias for XML PAth('')),1,1,'')  
---end  
  
--   SELECT   @PivotColumns= COALESCE(@PivotColumns + ',','') + QUOTENAME(Question)  
--FROM (SELECT distinct  Question  FROM #tempexcel  ) AS PivotExample  
   
   
  
  
--SELECT @colalias = ISNULL(@colalias + ', ', '') + QUOTENAME(TempAlias.Question) + ' As ' + QUOTENAME(TempAlias.Questionalias)  FROM   
--(SELECT   (Question+'('+'Source-'+Datasource+')'+'('+'View-'+ViewAccess+')') as Questionalias,Question  FROM #tempexcel   
--group by Question ,Datasource,ViewAccess ) AS TempAlias   
  
--select @colalias  
   
 IF OBJECT_ID('TEMPDB.dbo.##tempExec1') IS NOT NULL DROP TABLE ##tempExec1  
SET   @SQLQuery =   
 N'SELECT CountryName as Country ,CompanyName as Company ,CompanyType as [Company Type],  
 ProductName as Product,'+@PivotColumns+'   
 into ##tempExec1  
 FROM (  
  SELECT distinct CountryName ,CompanyName ,CompanyType,QuestionID,  
case  
    when '+cast(@DisplayModifiedDate as varchar(1))+'=1   
  
 then(   
 (case when isnull(ANSWER,'''')='''' then ''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'' else isnull(ANSWER,'''') end) + (case  when isnull(Annotation,'''')=''''  then ''''  else '+Char(10)+' ''<!DOCTYPE html><html><head></hea
d><body><p><ul><li>Annotation: </li></ul></p></body></html>''+isnull(Annotation,'''')  end)   
 + (case when (isnull(ANSWER,'''')!='''') or  ( isnull(Annotation,'''')!='''')  or (  ( isnull(ANSWER,'''')!='''') and  ( isnull(Annotation,'''')!=''''))  
 then  +'+Char(10)+' ''<!DOCTYPE html><html><body><p><ul><li>Last Updated:</li></ul></p></body></html> '' +  CONVERT(VARCHAR(10),  ModifiedDate, 126) else '''' end) )  
  
 else  
    ( (case when isnull(ANSWER,'''')='''' then ''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'' else isnull(ANSWER,'''') end) +   
   (case  when isnull(Annotation,'''')=''''  then ''''  else  ''<!DOCTYPE html><html><head></head><body><p><ul><li>Annotation: </li></ul></p></body></html>''+isnull(Annotation,'''')  end) )  
   end  as ANSWER   ,  
  
 ProductName  
   FROM #tempmerge1  
    
   )T  
   PIVOT  
   (  
   MAX(ANSWER) FOR QuestionID IN('+@PivotColumns+')    
   ) AS pvt'  
   END  
-- -- Commented to Included null values in #tempexcel table: where   ( isnull(ANSWER,'''') <> '''' or isnull(Annotation,'''') <> '''')   
  
--Execute dynamic query  
   
  
IF @LayoutType='PRODUCT'   
Begin  
EXEC sp_executesql @SQLQuery  
End  
  IF @LayoutType='Country'  OR @LayoutType='Question'  
Begin  
    
  EXEC sp_executesql @SQLQuery  
     
   --- Comp specific rows of Country-Product combination   
  select   *   
    into #tempcountprod1   
   from  (SELECT *, ROW_NUMBER() OVER (PARTITION BY T.product,T.country  ORDER BY T.[Company Type] desc) AS rownum  
      from   
      (select  distinct  * from ##tempExec1 where isnull(company,'')<>''  ) T )t1    
 where rownum=1  
    
    
   DECLARE @SQL1 nvarchar(max)  
    
   Declare  @QuestID1 nvarchar(max)  
  
  SELECT   @QuestID1= COALESCE(@QuestID1 + 'and ','') + '(isnull(NCS.'+QUOTENAME(QuestionId)+','''')='''' '+ 'or  isnull(NCS.'+QUOTENAME(QuestionId)+','''')=''<!DOCTYPE html><html><head></head><body><p><ul> </ul></p></body></html>'')'  
  FROM (SELECT    QuestionId  FROM #tempQuest1    ) AS Quest  
  
 --- Remove the Non comp specific blank rows  of same prod country combination   
  
SET @SQL = ' DELETE NCS    
 from #tempcountprod1 CS   
 inner join ##tempexec1 NCS on CS.Country=NCS.Country and CS.Product=NCS.Product  
  
  where isnull(NCS.company,'''')=''''  '  
      
  
IF @QuestID1 IS NOT NULL  
 SET @SQL1 = @SQL1 + 'and'+ @QuestID1  
   
    
EXEC(@SQL1)  
     
      select * from ##tempExec1  
   
 END  
    
  ---- pivot concept end   
    
IF @LayoutType='PRODUCT'   
Begin  
 select * from #tempProductalias1 ;  
End  
  IF @LayoutType='Country'  OR @LayoutType='Question'  
Begin  
 select * from #tempQuestionalias1 order by Question asc  
 END     
             
 End            
 --Modified by Cognizant for Company Reporting --End Change                         
 END                                
  
  
 -- Get Question Set Details                
 Select Distinct QS.ID, QS.Name                 
 From ReportQuestions RQ                  
 Join Question Q On RQ.QuestionID = Q.ID And RQ.Status = 'A'                   
 Join QuestionSet QS On Q.QuestionSetID = QS.ID                
 Where RQ.ReportID = @ReportID            
  
  
 -- Get Product Details                
 Select Distinct RP.ProductID, PL.Name+'-'+P.Name AS Name                
 FROM ReportProducts RP  JOIN Product P ON P.ID=RP.ProductID               
 JOIN ProductLines PL ON PL.ID=P.ProductLinesID                
 WHERE RP.Status = 'A'  AND RP.ReportID = @ReportID     
 Order by Name             
  
 -- Get Country Details                
 Select Distinct RC.CountryCode, RfC.CountryName                
 From ReportCountries RC JOIN RefxCountries RfC On RfC.CountryCode = RC.CountryCode                  
 Where RC.Status='A' AND RC.ReportID = @ReportID                
  --Added by Cognizant  for #438     
 AND  RfC.ExpirationDate >= GETDATE()                 
 order by RfC.CountryName                
              
  
 -- Get Question Details                
 --Modified by Cognizant for Defect #344 --Start Change           
 Select Distinct RQ.QuestionID, Q.Question,Qs.OrderNO,QSS.OrderNO,Q.OrderNO                  
 From ReportQuestions RQ  Join Question Q On Q.ID =RQ.QuestionID            
 JOIN QuestionSet QS ON QS.ID=Q.QuestionSetID           
 left outer JOIN QuestionSubSet QSS ON QSS.ID = Q.QuestionSubSetID                 
 Where RQ.Status='A' AND RQ.ReportID = @ReportID      
 AND Q.ViewAccess IN (SELECT * FROM dbo.UDF_GetViewAccessByUserType(@UserType))                       
 order by Qs.OrderNO,QSS.OrderNO,Q.OrderNO  ,RQ.QuestionID           
 --Modified by Cognizant for Defect #344 --End Change           
  
 UPDATE UserReports SET LastRunDate = GETDATE() WHERE ID=@ReportID                
  
END               
  
 