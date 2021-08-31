Gradecard has the ability to automatically upload a course's roster to the Gradecard Sheet. In this step we will set up a course's roster using Gradecard.

1. Download your course's roster as a CSV (comma-separated values) file and store it in `/roster`. 

1. (optional) Currently, Gradecard only supports the Carnegie Mellon University's [Student Services Suite (S3)](https://www.cmu.edu/es/s3-project/index.html) roster format. If your roster is not in the right format, convert it to match [this schema](https://github.com/shiftsayan/gradecard/blob/main/constants.py#L9). Note that Andrew ID is a unique ID assigned to every student.

1. Run `python main.py`. Alternatively, you use Gradecard as a script by making it an executable using `chmod +x main.py` and then running `./main.py`.

1. In the command-line interface (CLI) select the "Add students" option.

1. Now, in the CLI select the roster you want to sync. This roster will be copied to the `roster` sheet in the Gradecard sheet.