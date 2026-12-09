[![.github/workflows/tests.yml](https://github.com/php-mock/php-mock-mockery/actions/workflows/tests.yml/badge.svg)](https://github.com/php-mock/php-mock-mockery/actions/workflows/tests.yml)

# Mock PHP built-in functions with Mockery

This package integrates the function mock library
[PHP-Mock](https://github.com/php-mock/php-mock) with Mockery.

## Installation

Use [Composer](https://getcomposer.org/):

```sh
composer require --dev php-mock/php-mock-mockery
```

## Usage

[`PHPMockery::mock()`](https://php-mock.github.io/php-mock-mockery/api/class-phpmock.mockery.PHPMockery.html#_mock)
lets you build a function mock which can be equipped
with Mockery's expectations. After your test you'll have to disable all created
function mocks by calling `Mockery::close()`.

### Example

```php
namespace foo;

use phpmock\mockery\PHPMockery;

$mock = PHPMockery::mock(__NAMESPACE__, "time")->andReturn(3);
assert (3 == time());

\Mockery::close();
```

The namespace you pass to `PHPMockery::mock()` has to be the namespace of the
code which calls the function, not the namespace of your test. `__NAMESPACE__`
only works if both are in the same namespace. To mock `json_decode()` called
in `App\Service\SomeClass`:

```php
namespace App\Service {
    class SomeClass
    {
        public function someMethod()
        {
            return json_decode("[]");
        }
    }
}

namespace AppTest\Service {
    use App\Service\SomeClass;
    use phpmock\mockery\PHPMockery;

    PHPMockery::mock('App\Service', "json_decode")->andReturn("test");
    assert ("test" == (new SomeClass())->someMethod());

    \Mockery::close();
}
```

### Restrictions

This library comes with the same restrictions as the underlying
[`php-mock`](https://github.com/php-mock/php-mock#requirements-and-restrictions):

* Only *unqualified* function calls in a namespace context can be mocked.
  E.g. a call for `time()` in the namespace `foo` is mockable,
  a call for `\time()` is not.

* The mock has to be defined before the first call to the unqualified function
  in the tested class. This is documented in [Bug #68541](https://bugs.php.net/bug.php?id=68541).
  In most cases you can ignore this restriction. But if you happen to run into
  this issue you can call [`PHPMockery::define()`](https://php-mock.github.io/php-mock-mockery/api/class-phpmock.mockery.PHPMockery.html#_define)
  before that first call. This would define a side effectless namespaced function.

## License and authors

This project is free and under the WTFPL.
Responsible for this project is Markus Malkusch markus@malkusch.de.

### Donations

If you like this project and feel generous donate a few Bitcoins here:
[1335STSwu9hST4vcMRppEPgENMHD2r1REK](bitcoin:1335STSwu9hST4vcMRppEPgENMHD2r1REK)
