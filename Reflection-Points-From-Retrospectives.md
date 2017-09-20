Seung Ho (Brian) Lee (slee559):

Nipoon Patel (npat759):

Kevin Lewis():

Suhan Muppavaram(smup473):

Joel Jeevan (ajee773): Initially I had used material Design’s buttons for the UI, but our client specifically wanted bootstrap buttons and an orange themed UI. I have implemented the orange themed UI which is also responsive.

Young Hyun (Andy) Jang (yjan021):

Hao li Chen (hche767): Initially, I used the win32com library to deal with the doc/docx and ppt/pptx files which is only supported in the Windows. In order to make this project become more user-friendly, I used the python-docx and pptx to transfer files into txt which are supported in all the OS.

Run Qin (rqin005): The uploaded file was now saved anywhere at the beginning. The content of it was extracted and passed to Summarization function. But the user might want to do multi-actions on the uploaded files (such as summarizing contents and summarizing by keywords). Therefore, saving the file somewhere longer is necessary (no need to upload again). Furthermore, the client wants the system to do a daily clean job so that all the files uploaded can be deleted on one day. According to these decisions, I changed the code to save all the uploaded files in a particular folder so that the files would be reused easily and deleted later on.