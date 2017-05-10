Welcome to the workflow-prototype wiki!

This is a very rough prototype of a workflow framework. The basic premise is to decouple related workflows of a larger business workflow process by using autofac interception to create an event publishing/listening framework. The framework should be as non invasive as possible and easy to read/use.

See http://docs.autofac.org/en/latest/advanced/interceptors.html#enable-interception-on-types

### Publishing Events

Associate publishing class with EventPublisherInterceptor (see http://docs.autofac.org/en/latest/advanced/interceptors.html#associate-interceptors-with-types-to-be-intercepted)

Inject the IEventHub into the publishing class and call Enqueue with the name of the event.

    [Intercept(typeof(EventPublisherInterceptor))]
    public class Manager : IManager
    {
        private IEventHub _eventManager;

        public Manager(IEventHub eventManager)
        {
            _eventManager = eventManager;
        }

        public void DoSomething()
        {
            //Do some stuff

            _eventManager.Enqueue("SomeEvent");
        }
    }

### Handling Events

    public class EventHandler
    {
        [StringMatchListener("SomeEvent")]
        public void HandleEvent()
        {
            //Do some stuff
        }
    }

### Configuration

    var builder = new ContainerBuilder();

    //Register the publishing class
    builder.RegisterType<Manager>()
           .As<IManager>()
           .EnableInterfaceInterceptors();

    //Register the listening class
    builder.RegisterType<EventHandler>();

    //Register the WorkflowModule with the assembly that contains the listening class
    //This will also register the EventPublisherInterceptor and the IEventHub
    builder.RegisterModule(new WorkflowModule(typeof(EventHandler).Assembly));

    var container = builder.Build();

    return container;