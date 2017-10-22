# Google Code-In 2017 Tasks

### Note to mentors

Please provide as much detail as possible for tasks. Remember, these are secondary school students, and some may have limited programming experience. Tell them what they need to do to succeed, and where/whom they can ask for help.

### Note to students

To contribute to a project of your choice,

- Navigate to the project's repository
- Setup the project locally with instructions given in README
- Pick up an issue of interest, from the repository's issue tracker
- Fork the project on GitHub
- Add the changes required for fixing the issue, in a new git branch
- Push the changes to your fork
- Read the `CONTRIBUTING.md` (if it exists)
- Send a Pull Request to the project, by comparing across forks
- Wait for Travis CI build and reviews from mentor(s)
- Wait for your Pull Request to get merged
- Feel proud, pat yourself on the back and share your progress with your friends

# Example Tasks Grouped by Project

### daru

Repository link : https://github.com/sciruby/daru

Mentors : [Sameer Deshmukh](https://github.com/v0dro), [Victor Shepelev](https://github.com/zverok), [Lokesh Sharma](https://github.com/lokeshh), [Athitya Kumar](https://github.com/athityakumar), [Shekhar Prasad Rajak](https://github.com/Shekharrajak/)

1. [Issue #206](https://github.com/SciRuby/daru/issues/206) : Add support for `reset_index` method for `Daru::DataFrame`.
2. [Issue #234](https://github.com/SciRuby/daru/issues/234) : Add support for joining 2 `Daru::DataFrame`s by index.
3. [Issue #358](https://github.com/SciRuby/daru/issues/358) : Add support for `Daru::DataFrame#pivot_table` method to retain the `group_by` columns.
4. [Issue #227](https://github.com/SciRuby/daru/issues/227) : Add support for concatenation between `Daru::DataFrame` and `Daru::Vector`
5. [Issue #210](https://github.com/SciRuby/daru/issues/210) : Add support for 'mask' dataframes and vectors in `where` clause.

Find more issues at [issue-tracker](https://github.com/sciruby/daru/issues)

### daru-io

Repository link : https://github.com/sciruby/daru-io

Mentors : [Sameer Deshmukh](https://github.com/v0dro), [Victor Shepelev](https://github.com/zverok), [Lokesh Sharma](https://github.com/lokeshh), [Athitya Kumar](https://github.com/athityakumar), [Shekhar Prasad Rajak](https://github.com/Shekharrajak/)

1. [Issue #36](https://github.com/SciRuby/daru-io/issues/36) : Add support for parsing row names (index) in XLSX Importer.
2. [Issue #36](https://github.com/SciRuby/daru-io/issues/36) : Add support for handling formulas in XLSX Importer.
3. [Issue #36](https://github.com/SciRuby/daru-io/issues/36) : Add support for parsing row names (index) in XLSX Importer.
4. [Issue #51](https://github.com/SciRuby/daru-io/issues/51) : Add benchmarks for CSV Importer.
5. [Issue #51](https://github.com/SciRuby/daru-io/issues/51) : Add benchmarks for Excel Importer.
6. [Issue #51](https://github.com/SciRuby/daru-io/issues/51) : Add benchmarks for Excelx Importer.
7. [Issue #51](https://github.com/SciRuby/daru-io/issues/51) : Add benchmarks for HTML Importer.
8. [Issue #51](https://github.com/SciRuby/daru-io/issues/51) : Add benchmarks for JSON Importer.
9. [Issue #55](https://github.com/SciRuby/daru-io/issues/55) : Add tests for linkages between daru & daru-io calls.

Find more issues at [issue-tracker](https://github.com/sciruby/daru-io/issues)

### daru-view

Repository link : https://github.com/sciruby/daru-view

Mentors : [Sameer Deshmukh](https://github.com/v0dro), [Victor Shepelev](https://github.com/zverok), [Lokesh Sharma](https://github.com/lokeshh), [Athitya Kumar](https://github.com/athityakumar), [Shekhar Prasad Rajak](https://github.com/Shekharrajak/)


1. Clean up and improve the code quality. Try to Remove the disabled rubocop in the code. (1 Task per file)
2. Add more test-cases for Google charts, HighCharts, Nyaplot, data-tables and improve the coverage report.
3. Improve documentation and add examples to demonstrate the feature. (1 Task per file)
4. Improve IRuby notebook examples present in specs/dummy_iruby folder.
6. Add support for rubocop-rspec in the tests. (1 Task per file)
5. Add more examples in [demo_daru-view](https://github.com/Shekharrajak/demo_daru-view) for different Ruby web app frameworks.
6. Add Hanami web app and demonstrate the features of daru-view (similar to the rails, sinatra, nanoc) in [demo_daru-view](https://github.com/Shekharrajak/demo_daru-view) repo.  
 
Find more issues at [issue-tracker](https://github.com/sciruby/daru-view/issues)

### nmatrix

Repository link : https://github.com/SciRuby/nmatrix

Mentors : [Arafat Khan](https://github.com/arafatk), [Sameer Deshmukh](https://github.com/v0dro), [Dr John Woods](https://github.com/mohawkjohn)

1. [Issue #588](https://github.com/SciRuby/nmatrix/issues/588) : Add specs for `NMatrix::IO::Matlab`.
2. [Issue #595](https://github.com/SciRuby/nmatrix/issues/595) : Update to new TypedData system.
3. [Issue #593](https://github.com/SciRuby/nmatrix/issues/593) : Work on failing tests for NMatrix-JRuby 
4. [Issue #526](https://github.com/SciRuby/nmatrix/issues/526) : Add 100 exercises for NMatrix
5. [Issue #527](https://github.com/SciRuby/nmatrix/issues/527) : Merging Tutorials in the wiki

Find more issues at [issue-tracker](https://github.com/sciruby/nmatrix/issues)

### tensorflow.rb

Repository link : https://github.com/somaticio/tensorflow.rb           
Mentors : [Arafat Khan](https://github.com/arafatk)

1. [Issue #102](https://github.com/somaticio/tensorflow.rb/issues/102) : Resolve Installation issues across Multiple platforms and release docker containers.
2. [Issue #92](https://github.com/somaticio/tensorflow.rb/issues/92) : Check for all potential memory leaks in C and Ruby code. (1 Task for each leak found)
3. [Issue #82](https://github.com/somaticio/tensorflow.rb/issues/88) : Resolve issues with Strings and add support for multi dimensional string tensors. 
4. [Issue #68](https://github.com/somaticio/tensorflow.rb/issues/68) : Create a basic usage tutorial in Ruby with multiple examples and using other ScirRuby libraries too for visualization, plotting etc.

Find more issues at [issue tracker](https://github.com/somaticio/tensorflow.rb/issues)