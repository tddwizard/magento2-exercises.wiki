The essential files in any Magento module are `registration.php` and `module.xml` to define and activate the module.

Even for those, you can start with a test.

# Exercise:

Use `Magento\Framework\Module\ModuleList` to test if the module is enabled. Create **registration.php** and **module.xml** to make the test pass.

You can go a step further and test, if the module is enabled in the real environment, not only in the test environment, where all installed modules are enabled by default. This is explained in [The Skeleton Module Kata](http://vinaikopp.com/2016/02/05/01_the_skeleton_module_kata/) by Vinai Kopp ([Code](https://github.com/ProjectEight/Mage2Katas/blob/mage2katas_module_skeleton_kata/app/code/Mage2Kata/SkeletonModule/Test/Integration/SkeletonModuleConfigTest.php)).

## You will learn

- how to create a Magento 2 integration test
- how to use the object manager in integration tests