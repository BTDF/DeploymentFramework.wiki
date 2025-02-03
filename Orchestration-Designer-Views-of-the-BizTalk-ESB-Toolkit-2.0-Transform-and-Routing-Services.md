If you’ve worked with the BizTalk ESB Toolkit 2.0, you’ve probably used Orchestration Extenders in your itineraries.  The Toolkit includes two default orchestrations (services) named Microsoft.Practices.ESB.Services.Transform and Microsoft.Practices.ESB.Services.Routing.  These service names correspond to two orchestrations installed in the Microsoft.Practices.ESB BizTalk application, named Microsoft.Practices.ESB.Agents.Transform and Microsoft.Practices.ESB.Agents.Delivery, respectively.

These two orchestrations/services are somewhat mysterious since Microsoft chose not to release the Toolkit source code, and there is no detailed step-by-step documentation that describes what each orchestration does – not even a picture of the orchestration design surfaces.

After running some itineraries through BizTalk that used these two orchestrations, I launched the resulting instances in the Orchestration Debugger.  As you probably know, the Orchestration Debugger shows a close representation of the Visual Studio Orchestration Designer view, albeit without ports and with no ability to drill into Expression shapes, etc.

I screen captured the orchestration views in the debugger and made some annotations to make the Send and Receive shapes more apparent.  Since these will probably be useful to many other BizTalk developers, I’m sharing them in PDF and PNG formats.

I was also able to extract the original ODX XML’s and re-create an ODX file for each orchestration. This will let you open up either orchestration in the Orchestration Designer and view all of the code in Expression shapes, etc.

![Microsoft ESB Agents Transform](https://github.com/user-attachments/assets/24216322-32d5-4b61-ad82-810e34be7fda)
![Microsoft ESB Agents Delivery](https://github.com/user-attachments/assets/4e06bc8c-3901-464b-bf90-2720775e7905)

PDF versions:
- [Microsoft.ESB.Agents.Transform.pdf](https://github.com/user-attachments/files/18637820/Microsoft.ESB.Agents.Transform.pdf)
- [Microsoft.ESB.Agents.Delivery.pdf](https://github.com/user-attachments/files/18637819/Microsoft.ESB.Agents.Delivery.pdf)

ODX versions (download and remove the .pdf extension!):
- [Microsoft.ESB.Agents.Transform.odx.pdf](https://github.com/user-attachments/files/18637836/Microsoft.ESB.Agents.Transform.odx.pdf)
- [Microsoft.ESB.Agents.Delivery.odx.pdf](https://github.com/user-attachments/files/18637838/Microsoft.ESB.Agents.Delivery.odx.pdf)
