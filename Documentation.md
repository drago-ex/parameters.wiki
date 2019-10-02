## Register extension

Use the inject class in the presenter.
```
extensions:
	- Drago\Parameters\ParametersExtension
```

**Path to application directory:**
```php
$this->getAppDir();
```

**Path to public directory:**
```php
$this->getWwwDir();
```

**Path to temporary directory:**
```php
$this->getTempDir();
```

**Path to vendor directory:**
```php
$this->getVendorDir();
```
