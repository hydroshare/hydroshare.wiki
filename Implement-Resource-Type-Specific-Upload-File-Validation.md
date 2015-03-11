The following 2 methods in AbstractResource class are used for client side validation of uploaded file. These methods are inherited by each resource type class in HydroShare:

    @classmethod
    def get_supported_upload_file_types(cls):
        # NOTES FOR ANY SUBCLASS OF THIS CLASS TO OVERRIDE THIS FUNCTION:
        # to allow only specific file types return a tuple of those file extensions (ex: return (".csv", ".txt"))
        # to not allow any file upload, return a empty tuple ( return ())

        # by default all file types are supported
        return (".*")


    @classmethod
    def can_have_multiple_files(cls):
        # NOTES FOR ANY SUBCLASS OF THIS CLASS TO OVERRIDE THIS FUNCTION:
        # to allow resource to have only 1 file or no file, return False

        # resource by default can have multiple files
        return True

If your resource type resource can have any file types and more than one file (similar to GenericResource) then you don't need to modify code in your resource type app to implement upload file validation.

However, most likely your resource type only supports specific file types and may have only one file. The comments provided in the above 2 methods should help you to override these 2 methods in your resource class definition to meet the file validation requirements of your resource type.

You can also refer to the "hs_app_timeseries" to see how TimeSeriesResource class overrides these 2 methods .

There is also provision for server side file type/file content validation.