import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("garden_data.json")


def load_data():
    if not DATA_FILE.exists():
        return {"zones": []}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        if isinstance(data, dict) and isinstance(data.get("zones"), list):
            return {
                "zones": [
                    zone for zone in data["zones"]
                    if isinstance(zone, dict)
                    and isinstance(zone.get("id"), int)
                ]
            }
    except (json.JSONDecodeError, OSError):
        print("Warning: Could not load garden data.")

    return {"zones": []}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


def next_id(items):
    return max(
        (item.get("id", 0) for item in items),
        default=0
    ) + 1


def find_zone(data, zone_id):
    return next(
        (zone for zone in data["zones"] if zone.get("id") == zone_id),
        None
    )


def add_zone(data):
    name = input("Garden zone name: ").strip()
    plant_type = input("Plant type: ").strip()

    if not name or not plant_type:
        print("Zone name and plant type are required.")
        return

    if any(
        zone.get("name", "").lower() == name.lower()
        for zone in data["zones"]
    ):
        print("This garden zone already exists.")
        return

    try:
        target = float(input("Weekly water target (liters): "))
        if target <= 0:
            print("Water target must be greater than zero.")
            return
    except ValueError:
        print("Enter a valid water target.")
        return

    zone = {
        "id": next_id(data["zones"]),
        "name": name,
        "plant_type": plant_type,
        "weekly_target": target,
        "watering_sessions": []
    }

    data["zones"].append(zone)
    save_data(data)
    print("Garden zone registered successfully.")


def record_watering(data):
    try:
        zone_id = int(input("Enter garden zone ID: "))
    except ValueError:
        print("Invalid zone ID.")
        return

    zone = find_zone(data, zone_id)

    if not zone:
        print("Garden zone not found.")
        return

    try:
        amount = float(input("Water used (liters): "))
        if amount <= 0:
            print("Water amount must be greater than zero.")
            return
    except ValueError:
        print("Enter a valid water amount.")
        return

    session = {
        "date": datetime.now().strftime("%Y-%m-%d"),
        "amount": amount
    }

    zone.setdefault("watering_sessions", []).append(session)
    save_data(data)

    print("Watering session recorded.")


def show_zones(data):
    if not data["zones"]:
        print("No garden zones registered.")
        return

    print("\nGARDEN ZONES")

    for zone in data["zones"]:
        sessions = zone.get("watering_sessions", [])

        total = sum(
            session.get("amount", 0)
            for session in sessions
            if isinstance(session, dict)
            and isinstance(session.get("amount"), (int, float))
        )

        print("-" * 40)
        print(f"ID: {zone.get('id')}")
        print(f"Name: {zone.get('name')}")
        print(f"Plants: {zone.get('plant_type')}")
        print(f"Weekly target: {zone.get('weekly_target')} liters")
        print(f"Total recorded water: {total:.2f} liters")


def weekly_report(data):
    if not data["zones"]:
        print("No garden data available.")
        return

    today = datetime.now().date()
    week_start = today.fromordinal(today.toordinal() - today.weekday())

    print("\nWEEKLY IRRIGATION REPORT")

    for zone in data["zones"]:
        weekly_total = 0

        for session in zone.get("watering_sessions", []):
            if not isinstance(session, dict):
                continue

            try:
                session_date = datetime.strptime(
                    session.get("date", ""),
                    "%Y-%m-%d"
                ).date()

                if week_start <= session_date <= today:
                    amount = session.get("amount", 0)
                    if isinstance(amount, (int, float)) and amount > 0:
                        weekly_total += amount

            except ValueError:
                continue

        target = zone.get("weekly_target", 0)
        remaining = max(0, target - weekly_total)

        print(f"\nZone: {zone.get('name')}")
        print(f"Water used: {weekly_total:.2f} liters")
        print(f"Weekly target: {target:.2f} liters")
        print(f"Remaining target: {remaining:.2f} liters")

        if weekly_total >= target:
            print("Weekly target achieved.")
        else:
            print("Weekly target not yet achieved.")


def main():
    data = load_data()

    while True:
        print("\nSMART GARDEN IRRIGATION PLANNER")
        print("1. Add garden zone")
        print("2. Record watering session")
        print("3. View garden zones")
        print("4. Generate weekly report")
        print("5. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_zone(data)
        elif choice == "2":
            record_watering(data)
        elif choice == "3":
            show_zones(data)
        elif choice == "4":
            weekly_report(data)
        elif choice == "5":
            print("Garden planner closed.")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
