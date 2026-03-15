@Library("jenkins-shared-library")
 
def configMap = [
   // greeting : "Hello Jenkins"
   project:"roboshop",
   component:"payment"
]

if( ! env.BRANCH_NAME.equalsIgnoreCase('main')){
    javaEKSPipeline.call(configMap) // by default it will call,call funcn in this pipeline
}
else{
    echo "Please proceed with production process"
}
