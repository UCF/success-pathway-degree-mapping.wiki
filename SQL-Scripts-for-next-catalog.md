1. Change the source and target catalog year
2. Run these scripts one at a time in the correct order
3. One of them takes a long time


--exec CloneUCFDegrees @SourceCatalogId=2, @TargetCatalogId=3
--exec ClonePartnerDegree @SourceCatalogId=2, @TargetCatalogId=3

--exec UpdateUCFCourseId @TargetCatalogId = 3
--exec UpdateUCFDegreeId @TargetCatalogId=3

--exec CloneCourses @SourceCatalogId = 2
--exec CloneCourseMapper @SourceCatalogId = 2

--exec CloneCustomCourseMapper @SourceCatalogId = 2
--exec CloneCustomCourseSemester @SourceCatalogId = 2

--exec CloneNotes @SourceCatalogId = 2



--update [Catalog] set Active = 1 where id = 2
--update [Catalog] set [Current] = 1 where id = 2
--update [Catalog] set [Current] = 0 where id = 1



---Update these stored procedures
--CloneUCFDegrees
--ClonePartnerDegree
--CloneCourses
