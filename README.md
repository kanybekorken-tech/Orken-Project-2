using System;
using System.Collections.Generic;

public interface ICommand
{
    void Execute();
    void Undo();
}

public class Light
{
    public void On() => Console.WriteLine("Свет включен");
    public void Off() => Console.WriteLine("Свет выключен");
}

public class LightOnCommand : ICommand
{
    private Light _light;
    public LightOnCommand(Light light) => _light = light;
    public void Execute() => _light.On();
    public void Undo() => _light.Off();
}

public class LightOffCommand : ICommand
{
    private Light _light;
    public LightOffCommand(Light light) => _light = light;
    public void Execute() => _light.Off();
    public void Undo() => _light.On();
}

public class RemoteControl
{
    private ICommand _onCommand;
    private ICommand _offCommand;
    private Stack<ICommand> _history = new Stack<ICommand>();

    public void SetCommand(ICommand onCommand, ICommand offCommand)
    {
        _onCommand = onCommand;
        _offCommand = offCommand;
    }

    public void PressOn()
    {
        _onCommand.Execute();
        _history.Push(_onCommand);
    }

    public void PressOff()
    {
        _offCommand.Execute();
        _history.Push(_offCommand);
    }

    public void Undo()
    {
        if (_history.Count > 0)
        {
            var last = _history.Pop();
            last.Undo();
        }
        else
            Console.WriteLine("Нет команд для отмены");
    }
}

public class Program
{
    public static void Main()
    {
        Light light = new Light();
        ICommand lightOn = new LightOnCommand(light);
        ICommand lightOff = new LightOffCommand(light);

        RemoteControl remote = new RemoteControl();
        remote.SetCommand(lightOn, lightOff);

        remote.PressOn();
        remote.PressOff();
        remote.Undo();
    }
}
