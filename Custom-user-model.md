
There are different ways how to implement custom user model.

1. Extending default (via Proxy model or by adding OneToOneField) [user model](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#extending-the-existing-user-model)

**pros**: 
simplicity of implementation

**cons**:
* inability to use email instead of username when creating new user (which is kinda critical)
* Using related models results in additional queries or joins to retrieve the related data. Depending on your needs, a custom user model that includes the related fields may be your better option.

***

2. Custom user model inherits from [AbstractUser](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#substituting-a-custom-user-model)

**pros**:
possible to implement email vs. username registration

**cons**:
less manual work (here is a good example of [implementation](https://www.fomfus.com/articles/how-to-use-email-as-username-for-django-authentication-removing-the-username/))
***

3. Custom user model inherits from [AbstractBaseUser](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#specifying-a-custom-user-model)

**pros**:
possible to implement email vs. username registration

**cons**:
lots of manual work