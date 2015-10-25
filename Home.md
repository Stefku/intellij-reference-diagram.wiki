Welcome to the intellij-reference-diagram wiki!

# Notes for Plugin Dev
## Get PsiElement from Project with FQN
given FQN = "com.example.package#methodName(parameter)"

Get PsiClass:
```
JavaPsiFacade.getInstance(project).findClass("com.example.package", GlobalSearchScope.allScope(project))
```
