## 1. File Format
  - #### C/C++ file
    - angle brackets for system includes
    - double quotes for local includes
    - project header files should be relative to the root project directory
    ```
    #include <stdio.h>
    #incluce "ipaddress.h"
    #include "dtp/LxString.h"
    ```
  - #### Header File
    - should have a #ifndef HEADERFILE_H at the top and a corresponding #endif HEADERFILE_H at the bottom of the file
    ```
    #ifndef LXBASEOBJECT_H
    #define LXBASEOBJECT_H
    // Description of function DieWithError
    void DieWithError(char const *errorMessage); 
    //.....
    #endif // LXBASEOBJECT_H
    ```
    - for C++
      - header files must not use “using namespace”
      - class declaration should be laid out in the following format: public (lifecycle, operators, operations, access, inquiry), protected/private (member variables, member functions).


## 2. Naming
  - #### Variables
    - names should average 8 to 20 characters
    - named constants must be all uppercase using underscore to separate words
  - #### Method and Function
    - start with a lowercase letter and follow with lowercase letters
    - separate additional words within the method name with a capital letter
    - do not use underscores, hyphens, or other non-alphanumeric characters in names
    - Example: `isConnected()`, `getValue()`
  - #### Class
    - start with a capital letter and follow with lowercase letters
    - separate additional words within the class name with a capital letter
    - do not use underscores, hyphens, or other non-alphanumeric characters in names
    - Example: `class ObjectPrivileges`

## 3. Braces
  - opening and closing braces should appear in the same column
  ```
  if( numEspPorts < numMaxEspPorts )
  {
     /* Do something useful */
  }
  else
  {
     /* Do something not so useful */
  }
  ```

## 4. White space
  - space exist around binary operators (such as `=`, `&&`)
  - space *does not exist*  around unary operators (such as `++`, `~`)
  - spaces after opening parenthesis and before closing parenthesis
  - blank lines between code group
  ```
  while( true )

  if( port == 10 )

  for( int index = 0; index <= 10; index++ )
  ```
  - indentation should be 4 spaces per lexical level (*do not use Tabs*)

## 5. Comment
  - #### File Header
    - name of the file
    - a short description
    - the Avocent copyright notice
    -	information from source control system
    ```
    /**
     * @file Sample.h
     *
     * Short description of the file.
     *
     * Copyright (c) 2010 Avocent Corporation
     *
     * $Id$
     */
    ```  
  - #### Function Header
    -	a brief description of the function
    -	a description of each parameter passed to the function
    - the return information
    ```
     /**
      * Stores the OSCAR password in NV memory. If already in there, verifies
      * size and then overwrites previous.
      *
      * @param password - Buffer holding zero-terminated password string. Buffer
      * is assumed of fixed size no matter how long the password is.
      *
      * @retval NVMEM_OK - Stored ok.
      * @retval NVMEM_WRITE_ERR - Out of room.
      * @retval NVMEM_LENGTH_ERR - Data length does not match that of previously
      * stored value.
      */
     Status store( Password password )
     {
     ``` 
     
  - #### Struct and Enum member
    - Use of the  `//!<` style to the right of member
    ```
    typedef struct HelpScreen
    {
        Bitmap      bitmap;     //!< In case a status icon is being described.
        TextId      textId;     //!< For finding the text.
        UGuiObject *guiObject;  //!< If control disabled, so is text.
    } HelpScreen;
    ``` 

