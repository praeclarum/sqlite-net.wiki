# Performance

## Serializing 5000 objects on iOS 5 with an iPhone 4S

### Serialization
<table>
<tr><th>Serializer</th><th>Time</th></tr>
<tr><td>BinaryFormatter</td><td>0.6671089</td></tr>
<tr><td>BinaryWriter Explicit</td><td>0.1163388</td></tr>
<tr><td>BinaryWriter Reflection</td><td>0.4785611</td></tr>
<tr><td><b>sqlite-net</b></td><td><b>0.7273159</b></td></tr>
</table>

The following object was used in these tests:

	[Serializable]
	class TestObject {		
		public int Id { get; set; }
		public string Name { get; set; }
		public DateTime ModifiedTime { get; set; }
		public double Value { get; set; }
		public string Text { get; set; }
		public int Last { get; set; }
	}
