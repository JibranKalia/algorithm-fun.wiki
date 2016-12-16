Here how to ignore everything exept one directory "**MY_SUPER_DUPER_TEMPLATE_directory**" in some directory

Structure: /bitrix/templates/**MY_SUPER_DUPER_TEMPLATE_directory**

    /*
    !/bitrix
    /bitrix/*
    !/bitrix/templates
    /bitrix/templates/*
    !/bitrix/templates/MY_SUPER_DUPER_TEMPLATE_directory
    *.DS_Store
    *.gitignor


Source: [StackOverFlow](http://stackoverflow.com/questions/1248570/how-do-i-tell-git-to-ignore-everything-except-a-subdirectory)