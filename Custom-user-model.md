
There are different ways how to implement custom user model.
* Extending default (via Proxy model or by adding OneToOneField) [user model](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#extending-the-existing-user-model)
* Custom user model inherits from [AbstractUser](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#substituting-a-custom-user-model)
* Custom user model inherits from [AbstractBaseUser](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#specifying-a-custom-user-model)