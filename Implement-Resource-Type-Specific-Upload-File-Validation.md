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
