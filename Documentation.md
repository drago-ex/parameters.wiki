**Register extension**

Use the inject class in the presenter.
```
extensions:
	- Drago\Parameters\DI\ParametersExtension(%appDir%, %wwwDir%, %tempDir%)
```

**Path to application directory**
```php
$this->getAppDir();
```

**Path to public directory**
```php
$this->getWwwDir();
```

**Path to temporary directory**
```php
$this->getTempDir();
```

