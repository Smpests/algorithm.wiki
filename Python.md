### 单元测试

- test code template：
```
import unittest

class TestModuleName(unittest.TestCase):

    def setUp(self):
        // do something before run test method
        pass

    def tearDown(self):
        // do somethin after run test method
        pass

    def test_method(self):
        self.assertEqual(function("xxx"), 'XXX')

    def test_method_raiseException(self):

        with self.assertRaises(TypeError):
            function(badInput)
    
    @unittest.skip("skipping with message")
    def test_unfinish(self):
        // skip unfinished test
        self.fail("shouldn't happen")

    @unittest.skipIf(mylib.__version__ < (1, 3),
                     "not supported in this library version")
    def test_format(self):
        # Tests that work for only a certain version of the library.
        pass

    @unittest.skipUnless(sys.platform.startswith("win"), "requires Windows")
    def test_windows_support(self):
        # windows specific testing code
        pass
    
    @unittest.expectedFailure
    def test_fail(self):
        self.assertEqual(1, 0, "broken")


if __name__ == '__main__':
    unittest.main()
```
- 命令行操作

 > 执行某个模块|测试类|测试方法：`python -m unittest test_module<.TestClass><.test_method>`

 > 执行某个测试文件：`python -m unittest tests/test_something.py`
 
 > 获取更多执行细节：`python -m unittest -v test_module`

 > 自动搜索测试：`python -m unittest`
