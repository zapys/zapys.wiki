
There are different ways how to implement custom user model.
* Default user model + OneToOne relationship to custom model
* Custom user model inherits from [AbstractUser]([like that](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#substituting-a-custom-user-model))
* Custom user model inherits from [AbstractBaseUser](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#specifying-a-custom-user-model)