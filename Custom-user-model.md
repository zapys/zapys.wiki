
There are different ways how to implement custom user model.

1. Extending default (via Proxy model or by adding OneToOneField) [user model](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#extending-the-existing-user-model)

**pros**:

simplicity of implementation

**cons**:
* inability to use email instead of username when creating new user (which is kinda critical)
* These profile models are not special in any way - they are just Django models that happen to have a one-to-one link with a user model. As such, they aren’t auto created when a user is created, but a _[django.db.models.signals.post_save](https://docs.djangoproject.com/en/4.1/ref/signals/#django.db.models.signals.post_save)_ could be used to create or update related models as appropriate. Using related models results in additional queries or joins to retrieve the related data. Depending on your needs, a custom user model that includes the related fields may be your better option, however, existing relations to the default user model within your project’s apps may justify the extra database load.

***

2. Custom user model inherits from [AbstractUser](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#substituting-a-custom-user-model)

**pros**:
possible to implement email vs. username registration

simplicity of implementation

**cons**:
less manual work
***

3. Custom user model inherits from [AbstractBaseUser](https://docs.djangoproject.com/en/4.1/topics/auth/customizing/#specifying-a-custom-user-model)

**pros**:

possible to implement email vs. username registration

**cons**:
lots of manual work